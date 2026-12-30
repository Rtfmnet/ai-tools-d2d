# Models (Antigravity)

Short, quota-friendly guide for choosing author and validator models across [AGENTS.md](./AGENTS.md).

## By Workflow Step

- **2. `REQUIREMENTS.md`:** Author with **Gemini Helium (High)** → Validate with **Gemini Neon (High)** (edge cases, testability, Non-Goals).
- **3. `ARCHITECTURE.md`:** Author with **Gemini Neon (High)** → Validate with **Gemini Carbon (High)** (stack/cost traps, data model, auth/token isolation, over-engineering).
- **4. `PLAN.md`:** Author with **Gemini Helium (High)** → Validate with **Gemini Neon (Medium / High)** (slice order, verifiability).
- **5. Execute slices:** Implement with **Gemini Helium (Medium / High)** → Validate with **automated tests first**, then **Gemini Neon (High)** only on security/auth, `one_time` deletion, or public-API diffs.

## Quick Rules

- **Fresh chat for validation:** Start a new chat referencing `AGENTS.md`, `VISION.md`, and the target file/diff to avoid author bias.
- **Stay lean:** Save heavier models for Step 3 and security-sensitive code; skip extra LLM reviews on trivial edits.
