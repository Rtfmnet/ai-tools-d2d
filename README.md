# ai-tools-d2d

Personal **device-to-device (D2D)** hub for sharing text, persistent notes/lists, files/photos, and programmatic API payloads between your own devices (mobile, PC, and Antigravity IDE).

## Core Use Cases

1. **Single-user personal hub** — designed for one owner (`me`), zero multi-tenant bloat.
2. **One-time drops (ephemeral)** — pass quick info from one device to another (codes, links, key info to remember) with optional **burn-after-read** or short TTL (`1h` / `24h`).
3. **Persistent synced text & lists** — keep editable notes/checklists (e.g., shopping list) accessible and updatable from any device.
4. **Device/App API → Antigravity IDE** — ingest structured feedback, logs, or screenshots from your own apps/games (e.g., `battleship-android`) via a scoped write-only API token and pull them directly into Antigravity IDE via CLI or MCP.
5. **File & photo sharing** — upload photos/files either as one-time drops or organized under a specific **topic**.

## Unified Concept (Low Complexity Budget)

All use cases collapse into a single model: **Items** grouped by optional **Topics**.

| Field | Purpose |
| --- | --- |
| `id` | Unique item ID |
| `topic` | Optional bucket (e.g., `inbox`, `shopping`, `game-feedback`, `photos`) |
| `mode` | `one_time` (burn-after-read), `ephemeral` (TTL), or `persistent` (keep/edit) |
| `kind` | `text`, `checklist`, `file`, `api_event` |
| `payload` | Text/markdown/JSON content |
| `attachment` | Optional object storage key + mime type + size |
| `expires_at` | Optional auto-cleanup timestamp |
| `status` | `active` / `read` / `archived` |

## Proposed Architecture Options

| Option | Stack | Est. Cost | Pros | Tradeoffs |
| --- | --- | --- | --- | --- |
| **A. Cloudflare Edge (Recommended)** | Cloudflare Workers (Hono) + D1 (SQLite) + R2 (files) + Pages (PWA) | **$0/mo** (free tier, 0 egress on R2) | Always-on, no cold pause, global, single TS repo, Cron TTL cleanup | Small learning curve for Wrangler/D1/R2 |
| **B. Supabase + Static PWA** | Supabase (Postgres + Storage + Realtime) + Pages/Vercel | **$0/mo** (free) or $25/mo | Instant realtime sync & auth | Free tier pauses after 7 days of inactivity |
| **C. Self-Hosted + Tailscale** | Single Go/Node binary + SQLite on PC/VPS + Tailscale | **$0/mo** | 100% private, zero cloud vendor | Requires host PC online; external game builds need Funnel/VPS |
| **D. Zero-Build Glue (Alternative)** | Private Telegram Channel (with Topics + Bot API) + local Antigravity MCP/CLI | **$0/mo** | Native mobile app + share sheet out of the box | No true burn-after-read or editable checklist UX; tied to Telegram |

## Antigravity IDE Integration

- **Scoped Ingest Tokens**: Separate write-only token per app (e.g., `game-feedback` only) so dev/mobile builds never hold your master token.
- **Local CLI / MCP Server (`d2d`)**: Lets Antigravity list unread items by topic, download attached screenshots into your workspace, and mark items resolved.

## Planned MVP Milestones

- [ ] Choose architecture option (A / B / C / D)
- [ ] Scaffold backend API + auth (master token + scoped ingest tokens)
- [ ] Build mobile-first PWA with Android Web Share Target
- [ ] Add file/photo presigned upload + TTL cleanup
- [ ] Add local CLI / MCP server for Antigravity IDE
