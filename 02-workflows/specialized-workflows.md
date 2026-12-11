# Priority Specialized Workflows (`WF-01` to `WF-09`)

1. **`WF-01` Task Intake & Clarification:** Turns informal messages into a `Task Brief` with measurable Acceptance Criteria, `In/Out of Scope`, `Track 0–3` sizing, and 1-at-a-time blocking questions.
2. **`WF-02` Known-System Feature Development:** Targeted context recovery (no full-repo rescan), impact analysis, trade-off design, autonomous implementation, and full `G1–G7` verification.
3. **`WF-03` Known-System Bug Investigation:** Safe local reproduction, evidence-backed root cause analysis, blast-radius check, **Regression Test**, and minimal clean fix.
4. **`WF-04` Unfamiliar-System Discovery:** Strictly `T0 Read-Only` investigation via isolated `system-investigator` subagent producing an evidence-cited `System Discovery Report` (`Verified / Inferred / Unknown`).
5. **`WF-05` API Development & Integration:** Contract & backward-compatibility analysis, AuthN/AuthZ, boundary validation, error normalization, resilience (`Timeout`, `Retry with Backoff`, `Idempotency`), and PII-free observability.
6. **`WF-06` Database Change Preparation:** Schema & locking impact analysis, idempotent forward SQL, Transaction strategy, Rollback/Recovery plan, and Verification Queries (strictly script-only Manager handoff in `Work-Restricted Profile`).
7. **`WF-07` Refactoring:** Justified structural improvement preceded by **Behavior Lock** (`Characterization Tests`), kept strictly separate from feature changes.
8. **`WF-08` Testing & QA:** Risk-based test matrix (Happy, Boundary, Error, Security, Regression) producing deterministic behavioral evidence.
9. **`WF-09` Delivery & Documentation:** `G7` gate closure, assumption resolution (`Anti-Fossilization`), `Delivery Report`, rollback steps, and lean knowledge updates.
