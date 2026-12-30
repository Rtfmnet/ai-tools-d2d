# ai-tools-d2d — Requirements (Historical Input Only)

> **Version:** 1.0 · **⚠️ Do not treat this file as the spec.** The single source of truth for requirements, flow diagrams, and UI wireframes is [requirements.html](./requirements.html). This file is kept only as the original dictated input for reference.

## Original Expanded Use Cases (Archive)

### Constraints & Baseline (MVP)

- **Hosting:** Free hosting only (`$0/mo`; managed free tiers are allowed).
- **Open source:** Project code, libraries, and stack components must be open source.
- **Corporate PC compatibility:** Web UI must work in a standard browser on a corporate PC (no local installs).
- **Minimal manual setup:** Avoid manual Google setup (e.g., Google Cloud / OAuth configuration) if possible.
- **Platforms:** **Android** + **PC Web**.
- **Access split:** Simple personal access (UI and API read) plus a separate write-only token for external apps/games.
- **No history** for `default` topic and **no offline editing** for lists in MVP.

### 2.1 Quick Info Transfer (`default` topic)

- **Send — Mobile (Android):**
  - Open the app and send text, a link, or a file.
  - From any other app, tap **Share** → select our app → sends whatever the source app shares (link, text, file, etc.).
- **Send — PC Web:**
  - Open the website and send text, a link, or a file.
- **Receive — Mobile (Android):**
  - Open the app and see the latest text, link, or file.
  - Actions: copy text to clipboard, download file, or **Share** (text/file) to other apps.
  - *Notification (optional for MVP — architect decides based on risks/complexity):* when a new message arrives in `default` topic (ideally even when the app is closed), show a notification; tapping it opens the item with the same actions (`Copy` / `Download` / `Share`).
- **Receive — PC Web:**
  - Open the website, see the latest item, copy text to clipboard, or download file.
- **Behavior:**
  - Every new send **replaces** the previous item in `default` topic (including sends from external apps via API). If nothing new was sent, the previous item stays.
  - Web UI updates **dynamically without reloading the page**.
  - **No history** on either web or mobile.
  - *Optional (if it does not add complexity, especially for mobile Share):* sending and receiving **file + text together** in one item.
  - *File size limit:* left to the architect based on free-tier constraints.

### 2.2 Lists (OneNote-lite)

- Available on both **Android** and **PC Web**.
- **CRUD** for lists and for items (lines) inside each list.
- Each list consists of text lines; each line can optionally have a checkbox.
- UX/UI similar to **OneNote**, simplified for our scope: a **flat list of lists** (no hierarchy, notebooks, or sections).
- **Cross-device sync** (online only; no offline editing in MVP):
  - Resolve conflicts **automatically** without prompting the user.
  - Different lines edited → merge changes.
  - Same line edited → last write wins, and **notify the user** if their change was overwritten by another device.

### 2.3 API (App → `default` topic → Web / IDE)

- **Send via API (e.g., from another mobile app or game):** user taps **Send** → the app calls the API (with a scoped write-only token) and sends text, a file, or a link (or file + text, if supported) into `default` topic.
- **Read:** user views the item on PC Web **or reads it via API** (e.g., asks AI in Antigravity IDE to fetch what is currently in `default` topic) using personal access.

### 2.4 Post-MVP / Potential Later Features

- **Multiple topics** (beyond `default`, e.g., to keep app/game feedback separate from personal quick transfers).
- **Voice-to-text** recording/dictation.

### 2.5 Reference Links

- [new-ai-experiments-spec-kit-notes](https://github.com/Rtfmnet/new-ai-experiments-spec-kit-notes) *(private repo)*: earlier similar note-tracker (`Python` + `SQLite` + `HTMX`) referenced for free hosting and corporate-PC compatibility; avoid manual Google setup if possible.
- [kill-p](https://github.com/Rtfmnet/kill-p) *(public repo)*: working native Android app (`Java`/APK) with tested voice-to-text — consider using it as a starting point for the mobile app unless the architect chooses a better alternative (voice-to-text itself is post-MVP).
