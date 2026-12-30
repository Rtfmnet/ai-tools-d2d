# AGENTS.md

> **Version:** 1.0

Guidelines for AI agents working in `ai-tools-d2d`. Start here and follow [VISION.md](./VISION.md) for product intent and guiding rules.

## Workflow (Lightweight Spec-Driven Development)

Keep the process lean — no heavy frameworks (e.g., BMAD) or extra scaffolding. Follow this sequence with a **human review gate** between each step:

1. [VISION.md](./VISION.md) *(done)* — Why, guiding rules, high-level concept.
2. [requirements.html](./requirements.html) *(in progress)* — single source of truth (static HTML/CSS, no scripts/CDNs): short FR/NFR IDs, Non-Goals, simple flow diagrams, and low-fi UI wireframes. [requirements.md](./requirements.md) is historical input only — do not treat it as the spec.
3. `ARCHITECTURE.md` *(planned)* — Stack choice with a short inline Decisions & Trade-offs table, data model, API contract, and access-control model.
4. `PLAN.md` *(planned)* — Ordered, thin vertical slices with checkboxes and a verification check per slice.
5. **Execute** *(planned)* — Implement, verify, update `PLAN.md`, and commit slice by slice.

*(Add `Build / Test / Deploy` commands to this file once implementation begins.)*

## Working Rules

- **Wait for approval:** Do not create the next phase's doc or start coding until the current phase is approved.
- **Commit & push after each step:** Do not auto-commit or push mid-step. Once a step (or slice) is approved, commit and push it to create a clean start point for the next step.
- **Keep docs short & separate:** Target ~1–2 pages per doc. Keep *what* (`requirements.html`) stack-agnostic and separate from *how* (`ARCHITECTURE.md`). Use static HTML/CSS (no scripts/CDNs) for `requirements.html`.
- **Version spec docs:** Include a `Version: 1.0` header in spec docs (`AGENTS.md`, `VISION.md`, `requirements.md`, `requirements.html`) and bump it (`1.1`, `1.2`, …) on updates.
- **Make requirements testable:** Use short IDs (`FR-1`, `NFR-1`, …) and clear acceptance criteria (EARS style works well: *When `<trigger>`, the system shall `<behavior>`.*).
- **Guard against scope creep:** Include explicit Non-Goals / Out of Scope in specs.
- **Stay in sync:** Keep [README.md](./README.md), docs, and status lines aligned when changes land. Do not duplicate prose across files — link instead.

## Public-Repo Safety

This repository is **public**. Never commit or include real secrets, tokens, private service URLs/hosts, or personal data in docs, code, tests, or examples. Never `git push` unapproved work.
