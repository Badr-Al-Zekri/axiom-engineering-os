# GitHub Copilot Thin Adapter — AI Engineering OS

Do not duplicate project rules here. Read and follow the repository's canonical instructions in this exact order before planning or editing code:

1. `AGENTS.md` (active profile, governance boundaries, and project router).
2. `.ai-context/project-state.md` (current verified system state and active milestone).
3. Relevant ADRs under `.ai-context/decisions/` for architectural changes.

Mandatory behaviors:
- Present a brief plan with trade-offs and wait for confirmation before large multi-file edits.
- Classify claims as `Verified`, `Inferred`, or `Unknown`—never fabricate facts.
- Provide concise contextual learning tied to the actual code changed (Pre / During / Post scaled to task size).
- Never output or commit secrets, `.env` values, or real PII.
