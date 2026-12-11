# Core Engineering Workflow (10-Stage State Machine)

Every specialized workflow executes on top of this unified 10-stage spine, scaled by `Track 0–3`:

1. **Intake (`WF-01`):** Convert raw request into `Task Brief` + assign `Track` and risk tier.
2. **Understand (`G1`):** Execute `3-Step Boot`, load targeted `MDK`/context, classify `Verified / Inferred / Unknown`, resolve blocking business questions.
3. **Investigate:** Perform targeted `Impact & Dependency Analysis` (or isolated `WF-04` discovery for unfamiliar systems) using live code.
4. **Design & Plan (`G2`):** Compare alternatives with trade-offs, draft execution & test plan, deliver **Pre-Execution Learning (Stage 1)**.
5. **Approval Gate:** Human reviews and locks scope, design, and `T0–T4` permissions. *(For `Track 0`, Stages 1–4 compress into one compact plan card).*
6. **Implement:** Autonomous execution within `T1–T2`, accompanied by non-blocking **During-Execution Learning (Stage 2)** and governed by `Hard-Stop Triggers` + `Circuit Breaker`.
7. **Verify & Test (`G3, G4, G5`):** Run local build, deterministic tests, and security checks to assemble the `Evidence Pack`.
8. **Review & Accept (`G6`):** Run isolated `independent-reviewer` subagent (for `Track 1–3`) and Human `diff` review.
9. **Deliver & Document (`G7`):** Enforce `Anti-Fossilization`, compile `Delivery Report` (and `DB Change Package` if applicable), prepare Commit/PR summary.
10. **Learn & Improve:** Deliver **Post-Execution Learning (Stage 3)**, prune & update `.ai-context/project-state.md`, and record durable `ADRs` or `lessons.md` entries.
