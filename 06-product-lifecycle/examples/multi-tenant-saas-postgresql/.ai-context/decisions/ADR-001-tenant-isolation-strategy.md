---
id: "ADR-001"
title: "PostgreSQL Multi-Tenant Isolation Strategy"
status: "Proposed (AI)" # Change to Approved (Human) after review
date: "YYYY-MM-DD"
related_files: []
---

# ADR-001: PostgreSQL Multi-Tenant Isolation Strategy

## Context & Problem
The Tailoring SaaS serves multiple independent tailoring shops on a cloud-first PostgreSQL database. Customer measurement records, orders, and financial figures are strictly private per shop, while future Marketplace discovery requires controlled cross-shop catalog queries.

## Alternatives Considered
1. **Shared Database + Shared Schema (`tenant_id` column) + PostgreSQL Row-Level Security (RLS) + Application Query Filters:**
   - *Pros:* Lowest operational cost, simple single-schema migrations, native PostgreSQL defense-in-depth via RLS, and clean opt-in views for Marketplace catalog.
   - *Cons:* Requires disciplined `tenant_id` indexing and session context (`SET LOCAL app.current_tenant_id`) on every request.
2. **Schema-per-Tenant:**
   - *Pros:* Physical table separation per shop.
   - *Cons:* Complex migration fan-out across hundreds of shops, higher memory/connection-pool overhead, awkward cross-shop Marketplace queries.
3. **Database-per-Tenant:**
   - *Pros:* Maximum physical isolation.
   - *Cons:* Prohibitive cost and ops complexity for an early-stage SMB tailoring SaaS.

## Recommended Decision
Adopt **Option 1: Shared Schema (`tenant_id`) reinforced with PostgreSQL Row-Level Security (RLS)** plus mandatory application-level tenant middleware and automated cross-tenant integration tests at `G4/G5`.

## Risks & Verification
- **Risk:** Missing `tenant_id` filter or leaking pooled DB connection context across requests.
- **Verification:** Use transaction-scoped `SET LOCAL` per request, enforce non-superuser app DB role (so RLS cannot be bypassed), and require passing cross-tenant isolation tests in `G5`.
