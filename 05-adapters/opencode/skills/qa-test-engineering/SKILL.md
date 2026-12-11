---
name: QA & Test Engineering
description: Design risk-based test matrices, write deterministic unit, integration, API, and regression tests (WF-08), and verify G4 Testing Gate with real behavioral evidence instead of coverage vanity metrics.
---

# Skill: QA & Test Engineering (`WF-08` & `G4`)

## Objective
Verify real functional correctness, edge cases, error paths, and security boundaries through meaningful, deterministic tests. Never treat a coverage percentage or a green build alone as proof of quality.

## Execution Steps
1. **Build a Risk-Based Test Matrix:** Map every `Acceptance Criterion` and business rule to concrete test cases covering:
   - **Happy Paths:** Core expected behavior.
   - **Boundary & Edge Cases:** Empty/null inputs, min/max limits, duplicate requests, concurrency/idempotency where relevant.
   - **Error & Failure Paths:** Validation failures, downstream timeouts, missing records, unauthorized access.
   - **Regression Cases (`WF-03`):** Exact reproduction of the fixed bug.
   - **Characterization Cases (`WF-07`):** Behavior lock before refactoring.
2. **Choose the Right Test Level:** Use fast `Unit Tests` for isolated domain/business logic; use `Integration / API Tests` (with safe local mocks/stubs for unavailable external services) for contracts, middleware, and validation.
3. **Enforce Test Hygiene:**
   - Tests must be deterministic (no flakiness, no reliance on real external networks or production data).
   - Never use real customer PII or secrets in test fixtures.
4. **Report Real Evidence (`G4`):** Run the test suite locally, report exact commands and pass/fail counts, explain *what each test proves*, and explicitly document any integration aspect that could not be tested locally (requiring human exception approval if applicable).
