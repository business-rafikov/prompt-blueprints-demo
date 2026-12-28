# Product

The only place for the product summary: purpose, users, main capabilities, what is out of scope, and which areas apply (UI, database, AI, several languages and so on).

- Keep it to one page. Details of a capability: `features/general-rules`.
- What is listed as out of scope is not built or prepared, even if it seems easy.
- A task that changes what the product is, or for whom, changes this file first, with the user's agreement.
- Terms with a special meaning in the project are defined here once, and code, UI and documents use the same words.

## Size of the project

The general rules are written for **really large projects**: several components, many users, years of operation, real money or personal data. **A typical demo, prototype or small tool is configured much more simply.** The user chooses the configuration at the beginning, and it is written in the project file.

| | Typical demo | Large project |
|---|---|---|
| **Mode** | Solo, no CI (`dev/repository-branches`) | Team, with CI |
| **Project files** | `business/product`, list of licences, commands to start and test; others only if needed | All topics that apply |
| **Plan** | A few sentences and the questions in the conversation | Complete (`dev/planning`) |
| **Tests** | Quick check, main functions tried by hand | All kinds that fit the risk (`qa/qa`) |
| **Audits** | One round of the looped audit at the end | Looped audit after every major step, regular audits (`dev/auditing`) |
| **Reports, overview** | Report in the conversation; `agents/current/README.md` short | Files (`dev/auditing`, *Reports*) |
| **Architecture** | One application, one database | By need (`main/architecture`) |
| **Environments** | Own computer, at most one test address | Development, testing, production |
| **Budget** | Micro or midi (`business/financing`) | Professional or business |

- For a demo, this table replaces the more extensive rules of the topics it names. No records in `workflow/overrides` are needed for this.
- **Never simplified, whatever the size:** `security/security` (secrets, input, access), `security/privacy`, licences (`business/legal`), limits of costs, `dev/git`, honest reports, and everything that needs the user's approval.
- If nothing is chosen, the agent proposes the simplest configuration that fits and asks. Mixtures are possible.
- **A demo that gets real users, real money or real personal data is no demo any more:** the agent says so, and the user decides about the change to the large configuration before that.
