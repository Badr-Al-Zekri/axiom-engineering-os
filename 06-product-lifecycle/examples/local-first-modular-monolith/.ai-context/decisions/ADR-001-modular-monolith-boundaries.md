---
id: "ADR-001"
title: "Modular Monolith Layering & Offline-First Dependency Policy"
status: "Proposed (AI)" # Change to Approved (Human) after review
date: "YYYY-MM-DD"
related_files: []
---

# ADR-001: Modular Monolith Layering & Offline-First Dependency Policy

## Context & Problem
`PrivateAIPlatform` needs to support multiple cohesive capabilities (Local AI API Gateway, Key/Permission Management, Usage Tracking, Licensing) on Windows with offline-first constraints, without premature microservice complexity.

## Decision
1. Maintain a single deployable **Modular Monolith** with strict inward dependencies (`Api -> Application -> Domain`, `Infrastructure -> Application/Domain`).
2. Communicate across modules through explicit in-process interfaces/contracts so modules remain testable and extractable later if ever needed.
3. Minimize external NuGet dependencies in favor of .NET 10 BCL primitives to preserve offline build reliability.

## Risks & Verification
- **Risk:** Accidental cross-module coupling via shared DbContext or direct Infrastructure references.
- **Verification:** Enforce during `G2 Architecture Gate` and `G6 Independent Review`.
