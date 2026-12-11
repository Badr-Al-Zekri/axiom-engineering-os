---
name: Software Architecture & Refactoring
description: Perform impact and dependency analysis, evaluate architectural alternatives with trade-offs, enforce G2 Architecture Gate, author ADRs, and execute safe behavior-locked refactoring (WF-07).
---

# Skill: Software Architecture & Refactoring (`G2`, `WF-07`, `ADRs`)

## Objective
Ensure every structural change, feature design, or refactoring is proportional to the problem, consistent with existing `MDK` standards, maintainable, and backed by explicit trade-offs.

## Execution Steps
1. **Targeted Impact & Dependency Analysis:** Identify all affected layers (API, Application, Domain, Infrastructure, DB, External Integrations) using live source code (`Verified` paths only). Do not scan unrelated parts of the repository.
2. **Evaluate Alternatives with Trade-Offs:** For any non-trivial design choice (`Track 1–3`), compare at least 2 realistic options across: simplicity, consistency with current codebase/`MDK`, maintainability, testability, performance, and risk. Never recommend a pattern just because it is popular.
3. **Check `G2 Architecture Gate`:**
   - Confirm alignment with `MDK/Architecture` (flag existing codebase violations as tech debt rather than copying them).
   - Confirm zero unapproved breaking changes to public APIs or shared contracts.
   - Author a lightweight `ADR` in `.ai-context/decisions/ADR-NNN.md` (status: `Proposed (AI)`) **only** for significant, high-impact technical decisions.
4. **Safe Refactoring Protocol (`WF-07`):**
   - Justify the concrete engineering reason (no cosmetic-only rewrites).
   - **Behavior Lock First:** Verify existing tests cover current behavior, or write `Characterization Tests` *before* changing structure.
   - Keep refactoring strictly separate from functional feature changes so diffs and rollbacks stay clean.
5. **Pre-Execution Learning:** Explain component responsibilities, layer interactions, why the recommended design wins, and what risks remain.
