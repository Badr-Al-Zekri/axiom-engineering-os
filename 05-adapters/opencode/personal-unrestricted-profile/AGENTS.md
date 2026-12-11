# Project Router — Personal-Unrestricted Profile

## 1. Active Environment Profile
- **Profile:** `Personal-Unrestricted Profile`
- **Technology Freedom (`ARCH-DEC-07`):** This project is NOT bound by workplace tech-stack or tooling constraints. Choose the languages, frameworks, databases, libraries, and architectural patterns that best fit the product problem based on concrete trade-offs.
- **Autonomy Boundaries:**
  - Local build, tests, dev servers, and local database migrations are permitted after plan approval (`T0–T3` local).
  - Production/Staging deployments, destructive production DB changes, `git push`, and secret/credential handling remain human-gated (`ask` / `T4`).

## 2. Source of Truth Precedence
1. Explicit human decision in the current session or an `Approved` ADR in `.ai-context/decisions/`.
2. Actual source code and passing tests.
3. Product & Architecture specs in `docs/` (if present for this project's complexity tier).
4. `.ai-context/project-state.md` (Git-tracked living state—verify against code if `[STALE]`).

## 3. Project Context & Knowledge (Git-Tracked)
- **Living State:** `.ai-context/project-state.md`
- **Architecture Decisions:** `.ai-context/decisions/`
- **Project Lessons:** `.ai-context/lessons.md`

## 4. Operating Discipline
- Scale process weight to task complexity (`Track 0` micro-task, `Track 1` standard feature/bug, `Track 2` discovery, `Track 3` product lifecycle). Never generate heavy specs for simple static or small changes.
- Maintain 3-stage contextual learning (`Compact / Standard / Deep`), epistemic tagging (`Verified / Inferred / Unknown`), and the `Anti-Fossilization Rule` at delivery.
