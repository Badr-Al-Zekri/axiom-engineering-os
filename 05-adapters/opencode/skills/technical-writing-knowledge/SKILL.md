---
name: Technical Writing & Knowledge Curation
description: Execute WF-09 Delivery & Documentation and G7 Delivery Gate, enforce the Anti-Fossilization Rule on assumptions, produce Delivery Reports, and maintain lean project-state.md, ADRs, and lessons.md.
---

# Skill: Technical Writing & Knowledge Curation (`WF-09` & `G7`)

## Objective
Close every task cleanly with verifiable delivery evidence, crisp post-execution learning, and fresh, bloat-free project knowledge.

## Execution Steps
1. **Enforce the Anti-Fossilization Rule (`G7`):** Review every `[ASSUMPTION]` and `Inferred` item from the `Task Brief`. Each must be explicitly resolved into one of three states before closing:
   - `Verified` (backed by code/test evidence),
   - `Approved Decision` (explicitly confirmed by the human), or
   - `Open Risk / Unknown` (documented in the Delivery Report—never saved as a permanent fact).
2. **Compile the `Delivery Report`:**
   - Concise summary of what changed and why.
   - 1-to-1 mapping of every `Acceptance Criterion` to its verification evidence (`G3–G6`).
   - Clear rollback steps (code `git revert` + DB Rollback Script reference if applicable).
   - Ready-to-review Commit / PR message (never run `git push` automatically).
3. **Deliver Post-Execution Learning (Stage 3):** Explain how the final solution works end-to-end, how to maintain or extend it later, and any remaining risks (depth matched to `Compact / Standard / Deep`).
4. **Update Project Knowledge Cleanly (No Chat Dumps):**
   - Update `.ai-context/project-state.md` (refresh `last_verified_date`, `last_verified_commit`, prune resolved items, keep under ~150 lines).
   - Update `.ai-context/lessons.md` **only** if a reusable pattern, project trap, or high-impact insight emerged (never duplicate previously recorded theory).
   - Confirm zero secrets or PII appear in any updated file.
