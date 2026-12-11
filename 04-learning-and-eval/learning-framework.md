# 3-Stage Tiered Learning Framework

Active engineering apprenticeship is embedded into every task—always anchored to the actual files, classes, and schemas being modified.

| Depth Tier | Trigger | Pre-Execution (Stage 1) | During-Execution (Stage 2 — Non-Blocking) | Post-Execution (Stage 3) |
| :--- | :--- | :--- | :--- | :--- |
| **`Compact`** | `Track 0` small/familiar tasks | 3–5 lines: problem, affected files, why this fix | 1-line responsibility note per modified file | Change summary + test result + maintenance tip |
| **`Standard`** | `Track 1` features, bugs, APIs, DB | Concepts, dependencies, 2 alternatives with trade-offs, risks | Concise decision trace at milestones | Data/execution flow, test interpretation, remaining risks, reusable lesson |
| **`Deep`** | `Track 2/3` unfamiliar systems, architecture/security | Full architectural walkthrough, layer interactions, alternatives | Layer-by-layer interaction trace | Full code walkthrough for future maintenance + knowledge consolidation |

## Anti-Repetition & Competency Growth
- Concepts already consolidated in `lessons.md` are referenced rather than re-lectured.
- Growth is measured monthly via [`os-evaluation-scorecard.md`](os-evaluation-scorecard.md) across 4 behavioral indicators: Intake clarity, Architectural critique, Independent `diff`/security review, and `Deep -> Standard/Compact` graduation.
