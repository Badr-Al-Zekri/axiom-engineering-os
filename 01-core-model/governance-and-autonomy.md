# Governance, Risk-Based Permissions & Autonomy Policy

## 1. Dual Environment Profiles (`ARCH-DEC-07`)
- **`Work-Restricted Profile`:** Tailored for restricted enterprise/workplace repositories (e.g., C#/.NET/ASP.NET Core on Windows/PowerShell, OpenCode V2.5.1, local context isolation via `.git/info/exclude`, strict SQL script-only DB handoff to Manager, controlled NuGet/Git operations).
- **`Personal-Unrestricted Profile`:** Tech-stack and tool-agnostic freedom for personal digital products, Git-tracked project knowledge, and broader local dev execution with human gates on remote pushes and production operations.

## 2. Decision Governance Matrix
| Decision Category | Owner | Rule |
| :--- | :--- | :--- |
| **Product & Business** | Human exclusively | AI explains impact, options, and recommendation, then asks 1 focused question. |
| **Autonomous Technical** | AI (within approved scope) | Executed without blocking; logged briefly in During-Execution trace. |
| **Gated Technical** | AI analyzes / Human approves | Requires Plan Approval Gate or `ADR` (architecture, security, API contracts, DB schema, dependencies). |
| **Restricted Ops (`T4`)** | Human exclusively | AI prepares verified scripts/packages only (DB execution in Work Profile, production deploys, secrets). |

## 3. Assumptions & Unknowns (`Proceed / Clarify / Stop`)
- **Proceed with `[ASSUMPTION]`:** Allowed only for low-risk, reversible, non-business technical details.
- **Clarify (1 Question at a Time):** Mandatory for missing business rules or high-impact ambiguity.
- **Anti-Fossilization Rule:** No `[ASSUMPTION]` or `Inferred` claim may enter permanent knowledge (`project-state.md` or `ADRs`) until verified or explicitly approved at `G7`.

## 4. Risk-Based Permission Tiers (`T0–T4`)
- `T0 Read-Only`: Code/docs/git inspection (auto-allowed; `.env` denied).
- `T1 Safe Local`: Local build and deterministic tests (auto-allowed).
- `T2 Scoped Modifications`: File edits strictly within approved plan scope (auto-allowed after Approval Gate).
- `T3 Controlled Operations`: Package installs, sensitive config edits, local services, `git commit` (`ask` in Work Profile; local dev allowed in Personal Profile).
- `T4 Restricted / Human-Only`: `git push` (Work), direct DB execution (Work), production deploys, secret rotation, destructive data ops (`deny` / Human-only).

## 5. Execution Hard-Stop Triggers & Circuit Breaker
Autonomous execution pauses immediately upon: (1) scope creep, (2) new business rule ambiguity, (3) unapproved architectural shift, (4) unexpected security/data risk, (5) ungranted `T3/T4` permission, or (6) **Circuit Breaker:** 3 consecutive failed attempts to resolve the same build/test error.
