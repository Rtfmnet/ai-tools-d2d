# ai-tools-d2d (Device-to-Device) — Vision

> **Status:** Early concept / exploration (no implementation yet).

## 1. The Idea

A lightweight personal **device-to-device (D2D)** hub to share information (text, persistent lists/notes, files, photos, and API payloads) across all of my own devices (mobile, PC, and Antigravity IDE).

**Core constraint:** Single-user personal tool (`me` only). Keep the UI, backend, hosting cost, and ongoing maintenance budget deliberately small.

---

## 2. Target Use Cases

1. **One-time info transfer (ephemeral):** Pass quick info from one device to another (e.g., key info to remember, codes, links) that shouldn't clutter long-term storage (burn-after-read or short TTL).
2. **Persistent synced text & lists:** Keep editable text/checklists on any device and sync across all other devices (e.g., shopping list, quick notes).
3. **Programmatic API ingress → Antigravity IDE:** Let my own apps/games push structured info (e.g., player/self feedback, logs, screenshots from a developed game) to a topic that Antigravity IDE can pull directly.
4. **File & photo sharing:** Send files/photos between devices either as a one-time drop or stored under a specific topic *(potential feature)*.

---

## 3. Unified Concept (Keeping Complexity Low)

Instead of building four separate tools, every use case maps to one primitive: **Items** organized by optional **Topics**.

- **Topic:** Logical bucket (e.g., `inbox`, `shopping`, `game-feedback`, `photos`).
- **Lifecycle mode:**
  - `one_time` — burn after read
  - `ephemeral` — auto-expire after TTL (`1h`, `24h`, `7d`)
  - `persistent` — kept and editable until manually deleted/archived
- **Content type:** plain text / markdown, checklist, file/photo attachment, or structured JSON event.
- **Auth split:**
  - Personal master access (full read/write across all topics)
  - Scoped write-only ingest tokens (e.g., a game build can only `POST` to `game-feedback`, never read personal notes or one-time secrets).

---

## 4. Feasibility Check — Will It Work?

**Yes.** The scope is a strong fit for a personal utility, provided three common failure modes are respected:

1. **Mobile friction:** Sending text/photos from a phone must take 1–2 taps (e.g., PWA with Android Web Share Target), otherwise the tool won't get used.
2. **Token isolation:** External apps/games must never embed a master token.
3. **Always-available reliability:** Avoid free hosting tiers that pause after inactivity; a personal drop-box needs to respond immediately even after weeks of silence.

---

## 5. Candidate Directions & Alternatives

| Option | Approach | Est. Cost | Maintenance | Notes |
| --- | --- | --- | --- | --- |
| **A. Cloudflare Edge** *(current front-runner)* | Workers + D1 (SQLite) + R2 (files) + Pages (PWA) + local Antigravity CLI/MCP | `$0/mo` | Low | Always-on, zero R2 egress fees, single TypeScript repo, Cron TTL cleanup. |
| **B. Supabase + Static PWA** | Postgres + Storage + Realtime + static frontend | `$0/mo` (or `$25/mo`) | Low | Fast to build, but free tier pauses after 7 days of inactivity. |
| **C. Self-Hosted + Tailscale** | Single Go/Node binary + SQLite on home PC/mini-server | `$0/mo` | Medium | Fully private, but requires the host PC to stay online; external API calls need Funnel/VPS. |
| **D. Zero-Build Glue (Alternative)** | Private Telegram Channel (with Topics + Bot API) + local Antigravity CLI/MCP (or Google Drive + webhook) | `$0/mo` | Minimal | Native mobile share sheet + files with no custom UI; weaker UX for burn-after-read secrets and editable checklists. |

---

## 6. Potential Low-Budget Extensions (Later)

- Android PWA Web Share Target (share text/links/photos directly from any app)
- Local Antigravity MCP server / CLI (`d2d`) to read/acknowledge `game-feedback` and download attached screenshots
- Optional client-side encryption for sensitive one-time drops
- Selective push/Telegram notification only for specific topics (e.g., new game feedback)

---

## 7. Open Questions Before Any Implementation

- [ ] Build custom (Option A) vs. zero-build glue (Option D)?
- [ ] Is a PWA enough on mobile, or is native Android share/widget UX required?
- [ ] Max file/photo size & retention policy?
- [ ] Should Antigravity pull items on demand (CLI/MCP) or watch/notify automatically?
- [ ] Do we want a private GitHub remote repo for this project?
