# Project Router — Multi-Tenant Men's Tailoring SaaS & Marketplace

## 1. Active Environment Profile
- **Profile:** `Personal-Unrestricted Profile` — **Full Product Lifecycle (`Track 3`)**
- **Architecture:** Cloud-First Modular Monolith with **PostgreSQL**, Bilingual **Arabic (RTL) & English (LTR)**.
- **Phased Product Scope:**
  - **Phase A (MVP Core):** Multi-tenant Men's Tailoring Shop Management (orders, customer measurements, tailoring workflow stages, invoicing/payments, shop staff RBAC).
  - **Phase B (Limited Marketplace):** Controlled storefront/discovery layer built cleanly on top of Phase A boundaries—do not let Marketplace complexity delay Phase A stability.

## 2. Non-Negotiable Engineering Guardrails
- **Tenant Isolation (`G5 Blocker`):** Every tenant-scoped query, command, file asset, and cache key MUST enforce strict tenant isolation (see `.ai-context/decisions/ADR-001-tenant-isolation-strategy.md`). Cross-tenant leakage is an automatic `Blocker`.
- **Pre-Implementation Gate:** Complete and approve `SRS`, `TDD`, foundational `ADRs`, and Readiness Report before starting `P3` implementation.
- **Bilingual First:** Design domain labels, validation messages, invoices, and UI layouts for Arabic (RTL) and English (LTR) from Day 1—never bolt localization on later.

## 3. Git-Tracked Context
- **Living State:** `.ai-context/project-state.md`
- **Decision Records:** `.ai-context/decisions/`
- **Specs:** `docs/srs.md`, `docs/tdd.md`, `docs/release-readiness.md`
