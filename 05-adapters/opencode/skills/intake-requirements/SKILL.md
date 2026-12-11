---
name: Intake & Requirements Analysis
description: Convert informal, ambiguous, or verbal work requests into a structured Task Brief with scope, measurable acceptance criteria, Track 0-3 sizing, and G1 Requirements Gate validation.
---

# Skill: Intake & Requirements Analysis (`WF-01` & `G1`)

## Objective
Transform raw messages, manager notes, or informal change requests into an actionable `Task Brief` before any design or code modification begins.

## Execution Steps
1. **Deconstruct the Raw Request:** Extract the underlying **Business Objective**, **Functional Requirements**, and **Non-Functional Requirements** (security, performance, compatibility).
2. **Define Explicit Boundaries:** Separate `In Scope` from `Out of Scope` to prevent scope creep during autonomous execution.
3. **Write Measurable Acceptance Criteria (`G1`):** Every criterion must be testable or verifiable with concrete evidence (no vague statements like "works well").
4. **Classify Environment & Sizing Track:**
   - Check active `Environment Profile` (`Work-Restricted` vs. `Personal-Unrestricted`).
   - Assign **Sizing Track**:
     - `Track 0 (Micro-Task)`: Low risk, narrow scope, familiar system → single compact plan card + `Compact` learning.
     - `Track 1 (Standard)`: Feature, bug fix, API, DB script, refactoring → full workflow + `Standard` learning.
     - `Track 2 (Discovery)`: Unfamiliar system/module → delegate `WF-04` to `system-investigator` subagent first + `Deep` learning.
     - `Track 3 (Product Lifecycle)`: New personal product or major release.
5. **Apply the Proceed / Clarify / Stop Rule:**
   - **Proceed with `[ASSUMPTION]`** only for low-risk, reversible, non-business technical details.
   - **Clarify (One Question at a Time)** for missing business rules or ambiguous acceptance criteria—always explain why the decision matters, 2–3 concrete options with trade-offs, and your recommendation before asking.
   - **Hard Stop** if requirements conflict with official `MDK` rules or security policies.

## Required Output
Produce a concise `Task Brief` containing: Objective, Requirements, In/Out of Scope, Measurable Acceptance Criteria, Track & Risk Tier, Verified Context, Logged `[ASSUMPTION]`s, Identified Risks, and at most one blocking question if needed.
