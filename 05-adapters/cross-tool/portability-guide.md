# Cross-Tool Portability Guide (Zone C — Hexagonal Boundary)

تم تصميم `AI Engineering OS` بحيث تبقى **100% من المنهجية والمعرفة والمهارات محمولة** بصيغة Markdown/YAML قياسية دون قفل على OpenCode.

## كيف تعمل نفس المنظومة على أدوات مختلفة؟

| الأداة | ملف التعليمات الذي تقرأه تلقائياً | مكان المهارات (`SKILL.md`) | ما الذي يتغير عند التبديل؟ |
| :--- | :--- | :--- | :--- |
| **OpenCode V2.5.1** | `AGENTS.md` (عالمياً ومشروعياً) | `~/.config/opencode/skills/` أو `.opencode/skills/` | لا شيء — الأداة الأصلية |
| **GitHub Copilot (VS Code / VS)** | `.github/copilot-instructions.md` | محوّل رقيق يشير إلى `AGENTS.md` | نسخ ملف `copilot-instructions.md` فقط |
| **Codex / أدوات `.agents/`** | `AGENTS.md` مباشرة | `~/.agents/skills/` أو `.agents/skills/` | نسخ مجلد `skills/` أو عمل Symlink واحد |
| **Claude Code / أدوات متوافقة** | `CLAUDE.md` (يشير إلى `AGENTS.md`) | `~/.claude/skills/` أو `.claude/skills/` | نسخ `CLAUDE.md` الرقيق فقط |

## قاعدة ذهبية لمنع التشتت
**لا تنسخ القواعد الهندسية أبداً داخل ملفات المحوّلات.** يظل `AGENTS.md` و`.ai-context/` مصدر الحقيقة الوحيد، وتقتصر ملفات المحوّلات (`.github/copilot-instructions.md` و`CLAUDE.md`) على سطور توجيه تشير إليهما فقط.
