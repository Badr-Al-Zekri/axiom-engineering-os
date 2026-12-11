# Full Product Lifecycle Guide (`Track 3` — `Personal-Unrestricted Profile`)

Activated strictly for new personal digital products or major releases (`Track 3`), while day-to-day features and bugs inside a release run via `WF-02` and `WF-03`.

## 4 Macro Phases (Covering Stages 1–17)
1. **P1: Discovery, Validation & Strategy (Stages 1–6):** Problem validation, market/user research (`product-researcher` subagent), MVP scope, and `Product Brief` or `SRS`. *Exit: Product Viability Gate.*
2. **P2: Design & Architecture (Stages 7–9):** UX/UI flows (including RTL/LTR bilingual parity), `TDD`, foundational `ADRs`, DB schema, and API contracts. *Exit: Architecture Readiness Gate (`G2`).*
3. **P3: Iterative Build, QA, Security & Performance (Stages 10–12):** Vertical-slice delivery using `WF-02` through `WF-08`. *Exit: Release Candidate Gates (`G3–G6`).*
4. **P4: Release Readiness, Deployment, Ops & Iteration (Stages 13–17):** Go/No-Go checklist, deployment & rollback verification, monitoring, and feedback loop into `WF-01`. *Exit: `G7 Release Gate`.*

## Artifact Scaling by Complexity
- **Low (e.g., Static Astro Portfolio):** 1-page `Product Brief` + `project-state.md` (zero SRS/TDD/DB overhead).
- **Medium (e.g., Local-First Modular Monolith):** `MVP Scope` + `ADRs` + module contracts + `project-state.md`.
- **High (e.g., Cloud-First Multi-Tenant SaaS):** Full `SRS`, `TDD`, tenant-isolation `ADR`, and `Release Readiness` checklist.
