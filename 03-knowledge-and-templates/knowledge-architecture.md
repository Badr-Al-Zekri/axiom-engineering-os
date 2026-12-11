# Knowledge & Context Architecture

Axiom replaces heavy multi-file wikis with a **Lean 4-File Core** per project:

1. **`AGENTS.md` (Thin Router at repo root):** Defines active `Environment Profile`, critical guardrails, and an index pointing to existing project guidelines (`MDK`) without duplicating them.
2. **`.ai-context/project-state.md` (Living Snapshot, <= ~150 lines):** Current verified system summary, active work, known tech debt, and open unknowns—pruned after every task.
3. **`.ai-context/decisions/ADR-NNN.md`:** Created only for significant architectural/technical decisions, distinguishing `Proposed (AI)` vs. `Approved (Human)`.
4. **`.ai-context/lessons.md`:** High-signal, project-specific traps and reusable patterns (no raw chat dumps or repeated textbook theory).

## Source of Truth Precedence
1. Explicit Human decision in the current session / `Approved` ADR.
2. Actual source code & passing tests (*current behavior*).
3. Official `MDK` project rules (*required standards*—deviations in code are flagged as tech debt).
4. `.ai-context/project-state.md` (secondary cache).
5. Chat history (ephemeral—never a permanent source of truth).

## 3-Step Session Boot & Staleness Detection
- **Boot:** Read `AGENTS.md` → read `project-state.md` + relevant `ADRs` → load *only* the `MDK` and code files touched by the current `Task Brief`.
- **Staleness (`[STALE]`):** Each context file tracks `last_verified_date` and `last_verified_commit`. Whenever live code contradicts stored notes, mark the note `[STALE]` and refresh from source code before planning.
