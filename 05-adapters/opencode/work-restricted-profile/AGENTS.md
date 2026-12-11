# Project Router — Work-Restricted Profile (Thin Router)

## 1. Active Environment Profile
- **Profile:** `Work-Restricted Profile`
- **Primary Stack:** C# / .NET / ASP.NET Core on Windows (PowerShell).
- **Database Policy (STRICT — T4 Human-Only):** Never execute SQL or database migrations directly against any database. For all database changes, produce a complete **DB Change Package** (idempotent SQL script, Transaction strategy, Rollback/Recovery strategy, Verification Queries, and execution notes) for delivery to the Manager.
- **Git & Packages Policy:** Do not run `git push`, do not install/upgrade NuGet packages without prior approval, and do not modify secrets or environment connection strings.

## 2. Source of Truth Precedence (Conflict Resolution)
1. Explicit human decision in the current session or an `Approved` ADR in `.ai-context/decisions/`.
2. Actual source code and passing tests (truth for *current behavior*).
3. Official project `MDK` guidelines below (truth for *required standards*; if existing code violates `MDK`, flag it as tech debt rather than copying the violation).
4. `.ai-context/project-state.md` (living cache—verify against code if potentially `[STALE]`).

## 3. Existing Project MDK Guidelines Index (Read On-Demand — Do Not Duplicate)
Replace the bracketed paths below with the exact relative paths in this repository, then load **only** the files relevant to the current task:
- **Architecture Rules:** `[PATH_TO_MDK/Architecture]` — Load for `Track 1–2` features, new services, or refactoring.
- **Coding Standards:** `[PATH_TO_MDK/Coding]` — Load before modifying or creating C# files.
- **Security Standards:** `[PATH_TO_MDK/Security]` — Load for API endpoints, auth, input validation, and `G5 Security Gate`.
- **Testing Standards:** `[PATH_TO_MDK/Testing]` — Load before designing or writing unit/integration/regression tests.
- **Business Core / Rules:** `[PATH_TO_MDK/Business-Core]` — Load during `Task Intake` (`WF-01`) and domain logic changes.

## 4. Local Context & State
- **Living State:** `.ai-context/project-state.md`
- **Decision Records:** `.ai-context/decisions/`
- **Project Lessons:** `.ai-context/lessons.md`
- **Templates:** Use `Task Brief`, `DB Change Package`, and `Delivery Report` templates from your `AI-Engineering-OS` library as needed.

## 5. Task Execution Checklist
1. Convert informal requests into a concise `Task Brief` (`Track 0` for small/low-risk tasks; `Track 1` for standard tasks; `Track 2` read-only discovery for unfamiliar modules).
2. Present Pre-Execution Learning + Plan and wait for explicit approval.
3. After approval, execute within approved files, run `dotnet build` and `dotnet test`, verify acceptance criteria, and deliver Post-Execution Learning + minimal update to `.ai-context/project-state.md`.
