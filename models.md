# Models (Antigravity)

Short, quota-friendly guide for choosing author and validator models across [AGENTS.md](./AGENTS.md).

## By Workflow Step

| Step | Author | Validator | Focus |
| --- | --- | --- | --- |
| **2. `requirements.html`** | Gemini Helium (High) | Gemini Neon (High) | Edge cases, testability, Non-Goals |
| **3. `ARCHITECTURE.md`** | Gemini Neon (High) | Gemini Carbon (High) | Stack/cost traps, data model, auth/token isolation, over-engineering |
| **4. `PLAN.md`** | Gemini Helium (High) | Gemini Neon (Medium / High) | Slice order, verifiability |
| **5. Execute slices** | Gemini Helium (Medium / High) | Tests first, then Gemini Neon (High)* | *Only on security/auth, list sync conflicts, or public-API diffs |

## Quick Rules

- **Fresh chat for validation:** Start a new chat referencing `AGENTS.md`, `VISION.md`, and the target file/diff to avoid author bias.
- **Stay lean:** Save heavier models for Step 3 and security-sensitive code; skip extra LLM reviews on trivial edits.
