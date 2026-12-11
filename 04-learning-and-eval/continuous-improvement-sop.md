# Continuous Improvement & Pruning SOP (`04-learning-and-eval`)

## 1. Monthly Pruning Rule (Preventing Bureaucracy Creep)
After completing the monthly `os-evaluation-scorecard.md`:
- **Delete or Simplify:** Any template section, checklist line, or instruction repeatedly skipped across 3+ tasks with zero quality loss MUST be simplified or removed.
- **Promote Repeated Fixes:** Any bug pattern or `Independent Reviewer` finding that appears twice should be added as a single crisp bullet in the relevant `SKILL.md` or `.ai-context/lessons.md`.
- **Keep `project-state.md` Lean:** Never allow `project-state.md` to exceed ~150 lines; archive or delete completed history.

## 2. Evidence-Based Gate for Adding `MCP Servers` or `OpenCode Plugins`
Do **NOT** add MCP servers or JS/TS Plugins speculatively (MCP tools consume context window; Plugins add maintenance overhead). Add one **only** when all 3 criteria hold:
1. **Measured Pain:** A manual repetitive step occurred in at least 5 real tasks.
2. **Clear Security Boundary:** Permissions and secret handling are verified under `Work-Restricted` or `Personal-Unrestricted` policy.
3. **Net Simplicity:** The automation reduces total friction without breaking `Cross-Tool Portability` of the core Markdown methodology.
