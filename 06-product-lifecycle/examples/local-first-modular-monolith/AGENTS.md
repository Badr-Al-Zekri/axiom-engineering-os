# Project Router — PrivateAIPlatform (Local-First Modular Monolith)

## 1. Active Environment Profile
- **Profile:** `Personal-Unrestricted Profile` — **Medium-Complex Engineering (`Track 1 / Track 2`)**
- **Stack:** C# / .NET 10, Modular Monolith (`Api`, `Application`, `Infrastructure`, `Domain`), Windows, **Local-First**.
- **Offline & Package Constraint (IMPORTANT):** Some development phases run offline or with restricted NuGet access. Prefer built-in .NET 10 BCL capabilities over unnecessary third-party packages; always justify any new NuGet dependency before adding it.

## 2. Architectural Guardrails (Modular Monolith)
- Enforce strict layer dependency direction: `Api -> Application -> Domain`, `Infrastructure -> Application & Domain` (`Domain` has ZERO infrastructure or framework dependencies).
- Treat **Local AI API Gateway**, **API Key Management**, **Permissions/Quotas**, **Usage Tracking**, **Configuration**, and **Licensing** as clear bounded modules with explicit interfaces.
- **Security (`G5` Strict):** Never hardcode or log API keys, license signing keys, or user prompts/secrets.

## 3. Local Context & ADRs (Git-Tracked)
- Read `.ai-context/project-state.md` and `.ai-context/decisions/` before designing new modules or cross-module contracts.
