# Database Change Package (`WF-06` — Manager Execution Handoff)

- **Task / Change Title:** `[Short title]`
- **Date:** `YYYY-MM-DD`
- **Target Database / Environment:** `[Name — NOT executed by AI]`
- **Risk Level:** `Low | Medium | High`

## 1. Change Summary & Impact Analysis
- **Purpose:** `[Why this DB change is needed]`
- **Affected Objects:** `[Tables, columns, indexes, views, stored procedures]`
- **Application & Locking Impact:** `[Nullability, backward compatibility with running app, table lock risk]`

## 2. Forward SQL Script (Safe / Idempotent)
```sql
BEGIN TRANSACTION;
BEGIN TRY
    -- Write idempotent DDL/DML changes here

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
    THROW;
END CATCH;
```

## 3. Rollback / Recovery Strategy
```sql
-- Exact rollback script (or explicit recovery steps if change is destructive)
```

## 4. Verification Queries (Run Before & After)
```sql
-- SELECT / schema checks confirming expected state after execution
```

## 5. Manager Execution Notes
- **Pre-requisites:** `[Backup / maintenance window / app deployment order]`
- **Expected Result:** `[Exact row count or schema output expected from verification queries]`
