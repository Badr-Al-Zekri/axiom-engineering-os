---
description: Run objective G5 Security & G6 Code Review in an isolated read-only subagent
agent: independent-reviewer
subagent: true
---
Execute an independent `G5 Security` and `G6 Code Review` on the current repository changes (`git diff`) and target scope:

$ARGUMENTS

Inspect the diff against the active `MDK` guidelines (referenced in `AGENTS.md`) and `.ai-context/project-state.md`. Return a **Review Verdict** (`PASS` or `FIX REQUIRED`) with severity-ranked findings (`Blocker / Major / Minor`) backed by exact `file:line` references. Do not edit any files.
