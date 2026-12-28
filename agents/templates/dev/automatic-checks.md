# Automatic checks

- **Pre-commit hook:** <folder of the script, or "none yet">
- **Protected branches:** <branches and conditions set on the hosting platform, or "none">

| Check | Enforces (topic) | Level | Command | Status |
|---|---|---|---|---|
| Secrets and key files | `main/security` | <level> | <command> | <planned> |
| Secrets and test addresses in the built page or app | `main/environment` | <level> | <command> | <planned> |
| Second term for AI outside the connector | `main/ai` | <level> | <command> | <planned> |
| Names of storages outside the one place, storage without `_demo` counterpart | `main/mobile` | <level> | <command> | <planned> |
| Pre-release, outdated or open versions | `main/build-logic` | <level> | <command> | <planned> |
| Licences of dependencies | `legal/licenses` | <level> | <command> | <planned> |
| Vulnerabilities of dependencies | `main/security` | <level> | <command> | <planned> |
| Container images and files | `main/containers` | <level> | <command> | <planned> |
| Open ports, foreign packages | `main/operating-system` | <level> | <command> | <planned> |
| Format, types, static analysis | `coding/general-rules` | <level> | <command> | <planned> |
| Shell scripts | `coding/shell` | <level> | <command> | <planned> |
| Security of the running application | `main/standards` | <level> | <command> | <planned> |
| Accessibility | `main/ui` | <level> | <command> | <planned> |
| Tests | `main/qa` | <level> | <command> | <planned> |
| Deprecated features and packages | `coding/generated-code` | <level> | <command> | <planned> |
| Changes of the general rules | `AGENTS.md` | <level> | <command> | <planned> |
| Structure of the rules, no placeholders in `agents/current/` | `AGENTS.md` | <level> | <command> | <planned> |
| Links in the project overview | `dev/auditing` | <level> | <command> | <planned> |

## Approved exceptions

| Check | Exception | Row in `main/approvals` |
|---|---|---|
