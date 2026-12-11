---
name: Database Script Engineering
description: Analyze schema and data impact and prepare safe, idempotent SQL change scripts with Transaction strategy, Rollback/Recovery plan, and Verification Queries (WF-06) while enforcing Work-Restricted DB boundaries.
---

# Skill: Database Script Engineering (`WF-06`)

## Objective
Produce safe, reviewable, manager-ready database change packages with zero accidental execution against restricted databases.

## Profile Enforcement (CRITICAL)
- **In `Work-Restricted Profile`:** Direct execution against any database (`sqlcmd`, `Invoke-Sqlcmd`, `dotnet ef database update`, etc.) is **STRICTLY FORBIDDEN (`T4`)**. Your deliverable is a complete **DB Change Package** handed off to the human developer to send to the Manager.
- **In `Personal-Unrestricted Profile`:** Local dev migrations are permitted after schema design approval; Staging/Production remain human-gated with full rollback and verification scripts.

## Execution Steps
1. **Inspect Schema & Impact:** Review existing entities, migrations, SQL scripts, or schema docs (`Verified` vs. `Unknown`). Analyze impact on nullability, default values, indexes, foreign keys, table locking, and running application compatibility.
2. **Author Idempotent Forward SQL Script:** Guard DDL/DML changes (`IF NOT EXISTS`, column checks) where supported so re-running is safe.
3. **Define Transaction Strategy:** Wrap changes appropriately (`BEGIN TRANSACTION / COMMIT / CATCH ROLLBACK` in SQL Server, or explicit note when DDL cannot run inside a transaction).
4. **Author Rollback / Recovery Strategy:** Provide an exact rollback script. If the change is destructive (e.g., dropping a column/data), flag **High Risk** and recommend an `Expand-Contract` phased migration instead.
5. **Write Verification Queries:** Include read-only `SELECT` / catalog queries the Manager can run immediately before and after execution to confirm success.
6. **Learning Output:** Explain *why* the chosen transaction, indexing, or locking strategy protects production data integrity.
