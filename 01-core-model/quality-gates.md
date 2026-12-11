# The 7 Evidence-Based Quality Gates (`G1–G7`)

Quality is embedded continuously from Intake to Delivery. A passing build or test coverage percentage is **never** accepted as standalone proof of quality.

| Gate | Entry | Success Criteria & Required Evidence | Evaluator | Failure & Exception Policy |
| :--- | :--- | :--- | :--- | :--- |
| **G1: Requirements** | Raw request | Clear objective, `In/Out of Scope`, measurable Acceptance Criteria, blocking questions resolved | AI + Human | Return to `WF-01`; no waiver on non-trivial tasks |
| **G2: Architecture** | `G1` passed | Aligned with `MDK`/architecture, trade-offs documented, no unapproved breaking changes | AI Architect + Human | Revise design; waiver requires `ADR` + Human sign-off |
| **G3: Implementation** | Plan approved | Clean build, scope adherence, clean `git diff` with zero unrelated edits | AI + Static Checks | Auto-fix up to 3 attempts (`Circuit Breaker`); no waiver on failed build |
| **G4: Testing** | `G3` passed | Passing Happy/Edge/Error tests + Regression test for bugs (behavioral evidence) | AI QA + Test Runner | Fix code/tests; unavailable external integration requires explicit Human waiver |
| **G5: Security** | `G3` passed | Input validation, AuthN/AuthZ, injection safety, zero secrets/PII in code or logs | Independent Reviewer | Immediate block & fix; **zero waivers** for secrets or auth bypass |
| **G6: Review** | `G4` & `G5` passed | Isolated `independent-reviewer` subagent verdict (`PASS`) + Human `diff` review | Independent Reviewer + Human | Return to implementation for Blockers/Majors |
| **G7: Delivery** | `G6` passed | 100% Acceptance Criteria evidenced, assumptions resolved, rollback plan, `project-state.md` updated | AI + Human | Block closure until resolved; Human approves documented partial delivery |
