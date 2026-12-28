# Templates

Blank forms for the project files in `agents/current/`. How they are used: `AGENTS.md`, *Templates*.

A template has the same path as the file that is created from it: `agents/templates/security/security.md` → `agents/current/security/security.md`. Exceptions:

| Template | File in `agents/current/` | Used |
|---|---|---|
| `coding/language.md` | `coding/<language>.md` | Once per language with rules of the project |
| `coding/frameworks/framework.md` | `coding/frameworks/<name>.md` | Once per framework with rules of the project |
| `coding/cms/cms.md` | `coding/cms/<name>.md` | Once per content management system |
| `coding/libs/libraries.md` | `coding/libs/<language>.md` | Once per language whose libraries have rules of the project |
| `data/synthetic-datasets/dataset.md` | `data/synthetic-datasets/<name>.md` | Once per dataset |
| `data/<kind>.md` of a storage system (`sql`, `nosql`, `key-value`, `search`, `messaging` and others) | The same name, or `data/<kind>-<name>.md` if there are several | Once per database |
| `workflow/decisions/decision.md` | `workflow/decisions/NNNN-short-title.md` | Once per decision |
| `dev/planning.md` | `workflow/plan-<short title>.md`, only for work over several sessions | Once per large block of work |
| `features/feature.md` | `features/<name>.md` | Once per feature |
| `main/i18n-l10n-glossary.md` | The same name | Once |
| `workflow/overrides/override.md` | `workflow/overrides/<area>.md` | Once per area |
| `reports/audit.md`, `reports/bill-of-materials.md`, `reports/technical-debt.md` | `reports/audits/<kind>/YYYY-MM-DD-<scope>.md` | Once per audit |
| `reports/progress.md` | `reports/progress/YYYY-MM-DD-<period or step>.md` | Once per report |

Without a template, because they have no project part or are not used: `coding/generated-code`, `dev/skills`.
