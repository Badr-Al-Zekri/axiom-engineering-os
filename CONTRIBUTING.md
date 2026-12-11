# Contributing to Axiom Engineering OS

Thank you for your interest in improving **Axiom Engineering OS**!

## Guiding Principles for Contributions
1. **Quality Over Complexity:** Do not add new templates, agents, or rules unless they solve a concrete, recurring engineering problem without adding unnecessary bureaucracy.
2. **Keep the Core Tool-Agnostic:** Methodology files under `01-core-model/`, `02-workflows/`, `03-knowledge-and-templates/`, `04-learning-and-eval/`, and `06-product-lifecycle/` must stay pure, portable Markdown/YAML. Tool-specific configs belong strictly under `05-adapters/<tool>/`.
3. **Verify Adapter Syntax:** Any changes to OpenCode configs (`*.jsonc`) or agent/skill/command frontmatter must match the official OpenCode V2 schema (`https://opencode.ai/config.json`).
4. **Zero Secrets or Proprietary Data:** Never include real API keys, company-specific internal paths, or customer PII in examples or templates.

## Submitting a Pull Request
1. Fork the repository and create a focused branch (`feature/<name>` or `fix/<name>`).
2. Explain the problem, trade-offs considered, and how you validated your change on a real task.
3. Keep diffs clean and proportional to the scope of your change.
