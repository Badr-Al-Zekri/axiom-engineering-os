<div align="center">

# Axiom Engineering OS
### An AI-Assisted Software & Product Engineering Operating System

**English** | [العربية](README.ar.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![OpenCode](https://img.shields.io/badge/OpenCode-V2.5.1%20Verified-10b981.svg)](05-adapters/opencode/)
[![Portable Core](https://img.shields.io/badge/Core-100%25%20Tool--Agnostic%20Markdown-6366f1.svg)](05-adapters/cross-tool/portability-guide.md)
[![Architecture](https://img.shields.io/badge/Architecture-3--Zone%20Hybrid%20Hexagonal-f59e0b.svg)](01-core-model/operating-model.md)

*Turn informal engineering requests into verified, maintainable software—while systematically growing real engineering mastery on every task.*

</div>

## Why Axiom Engineering OS?

Most AI coding setups collapse into one of two failure modes: **scattered ad-hoc prompts** that produce inconsistent code with zero institutional memory, or **over-engineered multi-agent bureaucracies** that burn tokens and slow daily work to a crawl.

**Axiom Engineering OS** (`axiom-engineering-os`) is a complete, disciplined **Socio-Technical Engineering Operating System** built for software engineers who want:

1. **Execution Reliability:** Turn informal, ambiguous requests—on both familiar and unfamiliar codebases—into structured requirements, trade-off-backed designs, verified implementations, and safe database/release handoffs.
2. **Active Engineering Apprenticeship:** Embed **3-stage contextual learning** (Pre / During / Post execution) into every task so the engineer builds lasting architectural and analytical competence rather than blindly copy-pasting AI output.
3. **Strict Governance Without Friction:** Enforce risk-based permissions (`T0–T4`), dual environment profiles (`Work-Restricted` vs. `Personal-Unrestricted`), evidence-based Quality Gates (`G1–G7`), and an execution **Circuit Breaker**—while scaling process weight down for small tasks (`Track 0–3`).
4. **100% Tool-Agnostic Portability:** Separate the **Portable Core** (pure Markdown/YAML workflows, knowledge, skills, and governance) from thin **Tool Adapters** (verified for **OpenCode V2.5.1**, with ready-made adapters for GitHub Copilot, Codex, and Claude-compatible tools).

## Architecture: The 3-Zone Hybrid Operating Model

Instead of a rigid vertical layer stack where governance and quality get bolted on too late, Axiom uses a **3-Zone Hybrid Architecture** (Workflow-Driven Core + Continuous Cross-Cutting Planes + Hexagonal Tool Adapter Boundary):

```mermaid
flowchart TB
    RawTask["Informal Request / Product Idea"] --> Intake["1. Intake & Lifecycle Router (Track 0-3)"]
    Intake -->|"Task Brief + Risk Tier"| WF["2. Workflow & State Engine (10-Stage Core)"]
    WF <-->|"3-Step Boot + Verified State"| KB["3. Knowledge & Context Engine"]
    WF <-->|"Skills + Isolated Subagents"| Orch["4. Agent & Skill Orchestrator"]

    subgraph ZoneB["Zone B: Continuous Cross-Cutting Planes"]
        Gov["Governance & Risk Plane (T0-T4 + Profiles)"]
        Qual["Quality & Verification Plane (Gates G1-G7)"]
        Learn["Learning & Improvement Plane (3-Stage Tiered)"]
    end

    ZoneB -.->|"Approval Gates & Circuit Breaker"| WF
    ZoneB -.->|"Evidence & Independent Review"| Orch
    ZoneB -.->|"Contextual Explanations & Lessons"| Human["Software Engineer"]

    Orch -->|"Portable Markdown Contracts"| Adapters["Zone C: Hexagonal Tool Adapter Layer"]
    Adapters --> OC["OpenCode V2.5.1 / Copilot / Codex"]
    Adapters --> Env["Local CLI / Git / SQL Script Export"]
    Env -->|"Verified Build & Test Evidence"| WF
```

## Key Capabilities

| Pillar | What Axiom Provides | Source Specification |
| :--- | :--- | :--- |
| **Dual Environment Profiles** | Clean separation between **`Work-Restricted Profile`** (e.g., strict DB script-only handoff, NuGet/Git guardrails, `.git/info/exclude` local isolation) and **`Personal-Unrestricted Profile`** (full tech-stack freedom, Git-tracked knowledge). | [`01-core-model/governance-and-autonomy.md`](01-core-model/governance-and-autonomy.md) |
| **10-Stage Core + 9 Workflows** | Unified state machine powering Task Intake (`WF-01`), Feature Dev (`WF-02`), Bug Investigation (`WF-03`), Unfamiliar-System Discovery (`WF-04`), API Integration (`WF-05`), DB Script Prep (`WF-06`), Behavior-Locked Refactoring (`WF-07`), Testing & QA (`WF-08`), and Delivery (`WF-09`). | [`02-workflows/specialized-workflows.md`](02-workflows/specialized-workflows.md) |
| **7 Evidence-Based Quality Gates** | Multi-layered gates (`G1 Requirements` → `G7 Delivery`) requiring concrete behavioral evidence—rejecting green builds or coverage vanity metrics as standalone proof. | [`01-core-model/quality-gates.md`](01-core-model/quality-gates.md) |
| **Lean 4-File Knowledge Engine** | Replaces bloated documentation with `AGENTS.md` (Thin Router) + `project-state.md` + `ADRs` + `lessons.md`, enforcing `Verified / Inferred / Unknown` tagging, `Anti-Fossilization`, and `[STALE]` drift detection. | [`03-knowledge-and-templates/knowledge-architecture.md`](03-knowledge-and-templates/knowledge-architecture.md) |
| **Minimal Practical Agent Topology** | **1 Primary Partner Agent + 7 Loadable Skills (`SKILL.md`) + 3 Isolated Read-Only Subagents** (`system-investigator`, `independent-reviewer`, `product-researcher`)—eliminating 12-agent coordination overhead while preserving objective, bias-free code/security reviews. | [`05-adapters/opencode/`](05-adapters/opencode/) |
| **3-Stage Tiered Learning** | Mandatory Pre / During (non-blocking) / Post explanations tied to real code, automatically scaled to `Compact`, `Standard`, or `Deep` depth. | [`04-learning-and-eval/learning-framework.md`](04-learning-and-eval/learning-framework.md) |
| **Full Product Lifecycle (`Track 3`)** | 4 Macro Phases (`P1–P4` covering all 17 stages from Discovery to Operations) with complexity-scaled templates (`Product Brief`, `SRS`, `TDD`, `Release Readiness`). | [`06-product-lifecycle/product-lifecycle-guide.md`](06-product-lifecycle/product-lifecycle-guide.md) |

## Repository Structure

```text
axiom-engineering-os/
├── 01-core-model/                 # Operating Model, Governance, Risk Matrix (T0-T4), Quality Gates (G1-G7)
├── 02-workflows/                  # 10-Stage Core State Machine & 9 Priority Specialized Workflows
├── 03-knowledge-and-templates/    # Knowledge Architecture, Living State, ADRs, Task/DB/Delivery Templates
├── 04-learning-and-eval/          # 3-Stage Learning Framework, Monthly Scorecard & Pruning SOP
├── 05-adapters/
│   ├── opencode/                  # Verified OpenCode V2.5.1 Configs, 7 Skills, 3 Subagents, 6 Slash Commands
│   └── cross-tool/                # Thin Adapters for GitHub Copilot, Claude-compatible & .agents tools
└── 06-product-lifecycle/          # Track 3 Product Lifecycle Guide, SRS/TDD/Release Templates & Example Overlays
```

## Quick Start (OpenCode V2.5.1 — 5 Minutes)

### 1. Install Global Core (Instructions, Policies, Skills, Subagents & Commands)
On Windows PowerShell (adjust `$HOME/.config/opencode` on macOS/Linux):
```powershell
$oc = "$HOME\.config\opencode"
New-Item -ItemType Directory -Force "$oc\skills", "$oc\agents", "$oc\commands" | Out-Null
Copy-Item ".\05-adapters\opencode\global\*" "$oc\" -Force
Copy-Item ".\05-adapters\opencode\skills\*" "$oc\skills\" -Recurse -Force
Copy-Item ".\05-adapters\opencode\agents\*" "$oc\agents\" -Force
Copy-Item ".\05-adapters\opencode\commands\*" "$oc\commands\" -Force
```

### 2. Attach to a Workplace Repository (`Work-Restricted Profile`)
Copy `05-adapters/opencode/work-restricted-profile/*` and `03-knowledge-and-templates/project-context/` (as `.ai-context/`) into your work repo root, then isolate locally without touching the team's `.gitignore`:
```powershell
Get-Content ".\05-adapters\opencode\work-restricted-profile\git-info-exclude-snippet.txt" | Add-Content "<WORK_REPO>\.git\info\exclude"
```
Update the `[PATH_TO_MDK/...]` placeholders in `AGENTS.md` to point to your repository's existing guidelines.

### 3. Attach to a Personal Project (`Personal-Unrestricted Profile`)
Copy `05-adapters/opencode/personal-unrestricted-profile/*` (or an example from `06-product-lifecycle/examples/`) into your personal repo and commit `AGENTS.md`, `.ai-context/`, and `.opencode/` directly to Git.

### 4. Start Using the Built-In Slash Commands
- `/intake <raw request>` — Turn an informal message into a verified `Task Brief` (`WF-01`).
- `/discover <module or path>` — Launch the isolated read-only `system-investigator` subagent (`WF-04`).
- `/db-script <schema change>` — Generate a safe, idempotent SQL `DB Change Package` with Transaction, Rollback & Verification Queries (`WF-06`).
- `/review` — Launch the isolated read-only `independent-reviewer` subagent for bias-free `G5 Security` & `G6 Code Review`.
- `/deliver` — Run `G7 Delivery Gate`, resolve assumptions, generate `Delivery Report`, and update `project-state.md`.
- `/product-phase <P1|P2|P3|P4> <product>` — Run a `Track 3` personal product lifecycle phase.

## Cross-Tool Portability

Axiom is **not locked to OpenCode**. To use the exact same methodology and project state in **GitHub Copilot (VS Code / Visual Studio)**, **Codex**, or **Claude-compatible tools**, copy the thin pointer adapters from [`05-adapters/cross-tool/`](05-adapters/cross-tool/) and follow [`portability-guide.md`](05-adapters/cross-tool/portability-guide.md).

## Contributing & License

Contributions, real-world workflow refinements, and additional tool adapters are welcome—see [CONTRIBUTING.md](CONTRIBUTING.md).
Released under the [MIT License](LICENSE) by **Badr Al-Zekri**.
