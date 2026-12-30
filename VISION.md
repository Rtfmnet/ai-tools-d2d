# ai-tools-d2d (Device-to-Device) — Vision

> **Status:** Early concept / exploration (no implementation yet).

## 1. The Idea

A lightweight personal **device-to-device (D2D)** hub to share information (text, persistent lists/notes, files, photos, and info posted or fetched via API) across my own devices (PC, mobile) as well as my tools (such as Antigravity IDE and my own apps/games).

**Guiding rules:**
- **Lean & high-value:** Single-user personal tool (`me` only). Keep the UI, backend, hosting cost, and ongoing maintenance deliberately small — while maximizing user experience and everyday value.
- **Starting points, not hard limits:** The use cases, tools, and formats below reflect current needs, not a rigid spec — the vision should stay flexible as new devices, tools, or workflows emerge.
- **General core, easy to evolve:** Favor simple, general building blocks over hard-coded use-case logic so features can be added, changed, or dropped without reworking the foundation.

---

## 2. Target Use Cases

1. **One-time info transfer:** Quickly pass a link, code, or short note to another device and remove it automatically after it is read.
2. **Synced notes & lists:** Keep editable notes and checklists (e.g., shopping list) synced across devices.
3. **App-to-IDE feedback:** Let my own apps or games share feedback, logs, or screenshots with an IDE (such as Antigravity) via API.
4. **File & photo sharing:** Send files or photos between devices — either as a one-time drop or saved under a topic *(potential feature)*.

---

## 3. Unified Concept (Keeping Complexity Low)

Instead of building four separate tools, every use case maps to one primitive: **Items** organized by optional **Topics**.

- **Topic:** Logical bucket (e.g., `inbox`, `shopping`, `game-feedback`, `photos`).
- **Lifecycle mode:**
  - `one_time` — removed automatically once read
  - `persistent` — kept and editable until manually deleted or archived
- **Content type:** plain text / markdown, checklist, file/photo attachment, or structured JSON data.
- **Access control (2 levels):**
  - **Personal access (for me):** Full access to read, edit, and delete across all topics on my devices and in Antigravity IDE.
  - **Topic send tokens (for apps/games):** Write-only keys locked to a single topic — e.g., a game can only *send* to `game-feedback` and can never read or touch anything else.

---

## 4. Feasibility Check — Will It Work?

**Yes.** The scope is a strong fit for a personal utility, provided three common failure modes are respected:

1. **Mobile friction:** Sending text/photos from a phone must take 1–2 taps (e.g., PWA with Android Web Share Target), otherwise the tool won't get used.
2. **Token isolation:** External apps/games must only ever embed a single-topic send token, never personal full-access credentials.
3. **Always-available reliability:** Avoid free hosting tiers that pause after inactivity; a personal drop-box needs to respond immediately even after weeks of silence.
