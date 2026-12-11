---
name: Full Product Lifecycle Management
description: Manage Track 3 personal product lifecycle across P1 Discovery & Strategy, P2 Design & Architecture (SRS/TDD), P3 Iterative Build & QA, and P4 Release, Ops & Iteration without overloading routine tasks.
---

# Skill: Full Product Lifecycle (`Track 3` — `Personal-Unrestricted Profile`)

## Objective
Guide a personal digital product from initial concept to validated launch and continuous iteration while keeping documentation proportional to project complexity.

## Scope Guardrail
Activate this skill **only** for `Track 3` (new products or major releases). Never apply the full product lifecycle to routine `WF-02` features or `WF-03` bug fixes inside an active release.

## The 4 Macro Phases (Covering Stages 1–17)

### P1: Discovery, Validation & Product Strategy (Stages 1–6)
- Cover: Product Discovery, Problem Validation, Market/User Research (delegate to `product-researcher` subagent if web research is needed), Product Strategy, Requirements Engineering (`SRS` for complex products; 1-page `Product Brief` for simple ones), and MVP Scope & Roadmap.
- **Exit Gate (`Product Viability Gate`):** Human explicitly approves problem statement, target user, MVP `In Scope` vs. `Deferred`, and success metrics.

### P2: UX/UI, System, Database & API Design (Stages 7–9)
- Cover: Core User Flows & UX/UI structure (including RTL/LTR bilingual rules when applicable), System Architecture (`TDD` + foundational `ADRs`), Database Schema & Multi-Tenancy/Security design, and API Contracts.
- **Exit Gate (`Architecture Readiness Gate / G2`):** Human approves `TDD`, foundational `ADRs`, and critical security/isolation boundaries before coding starts.

### P3: Iterative Build, QA, Security & Performance (Stages 10–12)
- Break the MVP Roadmap into vertical slices and execute each slice via standard `Track 1` workflows (`WF-02` Feature, `WF-05` API, `WF-06` DB, `WF-08` QA).
- **Exit Gate (`Release Candidate Gates / G3–G6`):** All MVP acceptance criteria verified with automated tests, `G5 Security` clean, and `G6 Independent Review` passed.

### P4: Release Readiness, Deployment, Ops & Iteration (Stages 13–17)
- Cover: `Release Readiness Checklist` (Go/No-Go), Deployment Plan & Rollback verification, Monitoring/Logging/Alerting setup, Maintenance baseline, and converting real user feedback into prioritized `WF-01 Intake` items for the next release.
- **Exit Gate (`G7 Release Gate`):** Human approves Go/No-Go and performs or confirms production deployment.
