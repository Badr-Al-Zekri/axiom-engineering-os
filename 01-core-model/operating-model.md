# Axiom Operating Model (3-Zone Hybrid Architecture)

Axiom replaces flat, overlapping layer stacks with **three orthogonal structural zones**:

## Zone A: Operational Core (4 Functional Engines)
1. **Intake & Lifecycle Router:** Transforms informal requests into structured `Task Brief`s and assigns one of four **Sizing Tracks**:
   - `Track 0 (Micro-Task)`: Low risk, familiar scope → compact plan card + `Compact` learning.
   - `Track 1 (Standard)`: Feature, bug, API, DB script, or refactoring → full 10-stage workflow + `Standard` learning.
   - `Track 2 (Discovery)`: Unfamiliar codebase/module → isolated read-only `WF-04` discovery + `Deep` learning.
   - `Track 3 (Product Lifecycle)`: New personal products or major releases (`P1–P4`).
2. **Workflow & State Engine:** Drives the 10-stage Core State Machine and 9 Specialized Workflows (`WF-01` to `WF-09`).
3. **Knowledge & Context Engine:** Maintains the `Lean 4-File Core` (`AGENTS.md`, `project-state.md`, `ADRs`, `lessons.md`) with `Verified / Inferred / Unknown` tagging and `[STALE]` drift detection.
4. **Agent & Skill Orchestrator:** Uses **1 Primary Partner Agent + 7 Loadable Skills (`SKILL.md`)** by default, delegating to **Isolated Read-Only Subagents** (`system-investigator`, `independent-reviewer`, `product-researcher`) only when context isolation or objective review independence adds concrete value.

## Zone B: Continuous Cross-Cutting Planes
Active across every stage of Zone A (never bolted on at the end):
1. **Governance & Risk Plane:** Dual Environment Profiles (`Work-Restricted` vs. `Personal-Unrestricted`), Decision Rights, `T0–T4` Permission Tiers, Approval Gates, and the `Circuit Breaker`.
2. **Quality & Verification Plane:** 7 Evidence-Based Quality Gates (`G1–G7`).
3. **Learning & Improvement Plane:** 3-Stage Tiered Learning (`Compact / Standard / Deep`), Lesson Consolidation, and Monthly OS Scorecard.

## Zone C: Hexagonal Runtime & Tool Adapter Layer
Decouples the portable Markdown/YAML methodology from execution runtimes (`OpenCode V2.5.1`, GitHub Copilot, Codex, Claude-compatible tools, local CLI, Git, and SQL script export).
