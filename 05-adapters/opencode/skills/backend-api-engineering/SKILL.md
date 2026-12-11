---
name: Backend & API Engineering
description: Implement features (WF-02), investigate and fix bugs with root-cause tracing (WF-03), and design/integrate resilient APIs (WF-05) with contracts, validation, auth, timeouts, retries, idempotency, and observability.
---

# Skill: Backend & API Engineering (`WF-02`, `WF-03`, `WF-05`)

## Objective
Deliver clean, verifiable, maintainable backend implementations and resilient API integrations aligned with project standards (`.NET / ASP.NET Core` in Work Profile; project-appropriate stack in Personal Profile).

## Feature Implementation (`WF-02`)
1. Load relevant `MDK/Coding` and `MDK/Business-Core` rules before editing files.
2. Execute strictly within the approved files and scope from the `Approval Gate`.
3. Provide a non-blocking **During-Execution Learning Trace** noting each modified file's responsibility and any minor technical decisions made.
4. Enforce the **Execution Circuit Breaker**: if the same build or test error fails after **3 consecutive fix attempts**, stop immediately and present root-cause diagnosis and options.

## Bug Investigation & Resolution (`WF-03`)
1. Reproduce safely in the local environment (`T1`) without touching sensitive/external environments.
2. Trace the **Root Cause** from actual code and logs; label hypotheses `Inferred` until proven.
3. Identify the **Blast Radius** (other callers or flows affected by the same bug or fix).
4. Write a **Regression Test** that fails before the fix and passes after (wherever locally feasible), then apply the minimal clean fix.

## API Development & External Integration (`WF-05`)
Verify every item before `G2` and `G5`:
- **Contract & Backward Compatibility:** Explicit DTOs, status codes, and zero silent breaking changes.
- **AuthN/AuthZ & Validation:** Enforce authorization and strict input validation at the boundary.
- **Error Handling:** Consistent, safe error responses without leaking stack traces or internal details.
- **Resilience (External Integrations):** Explicit `Timeout`, `Retry with Backoff` (for transient faults only), and `Idempotency` for state-mutating/financial calls.
- **Observability:** Structured logging with correlation IDs and **zero secrets or PII** in logs.
