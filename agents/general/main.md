Cross-cutting rules of the product. Each section corresponds to a file in `agents/current-project/main/`.

# Product

The only place for the product summary: purpose, users, main capabilities, what is out of scope, and which areas apply (UI, database, AI, several languages and so on).

- Keep it to one page. Details of a capability belong to `features`.
- What is listed as out of scope is not built or prepared, even if it seems easy.
- A task that changes what the product is, or for whom, changes this file first, with the user's agreement.
- Terms with a special meaning in the project are defined here once, and code, UI and documents use the same words.

# Approvals

Every individual approval the user has given for something the rules otherwise forbid or reserve to the user: dependencies, licence and gate exceptions, permissions, external tools, spending and changes to local settings. One row per approval, with its date, scope and conditions. An approval covers exactly its row; anything beyond needs a new one.

- **Add** a row in the same task as the approval. **NEVER** add a row without the user's explicit approval.
- **Change or withdraw** an approval only on the user's request: edit the row and say so in the *Scope* column with the date. Rows are not deleted while the approved item is in use.
- **Not here:** rejected options (`main/rejections`), and the reasons behind significant choices (`decisions`). Those may refer to a row but do not repeat it.
- Approval of a plan covers the plan. It does not need a row unless it includes something from the list above.

# Rejections

Options that were considered and rejected, with the reason, so that they are not proposed again without a new reason. Read the area's entries before proposing an alternative to a documented approach; if a rejected option comes up again, name the entry and what has changed since.

- **Add** a row in the same task as the rejection: the option, why it was rejected, the date and what was chosen instead. One or two lines; no history.
- **Revisit** only with a new reason; if the user then accepts the option, mark the row "reversed <date>" and document the new approach where it belongs.

# Architecture

Describes the components, what each is responsible for, how they depend on each other and the technology used. Text may be accompanied by diagrams in SVG format.

## Structure
- Choose the simplest structure that meets the known requirements. Several services, a queue, a cache or a plugin system need a reason that exists today.
- Each component has one responsibility and a defined interface. Dependencies go in one direction, without cycles.
- Business rules do not depend on the framework, the database, the UI or an external service. These are connected at the edges, so that they can be replaced and tested.
- An external service is called through one adapter of our own, never directly from many places.
- Rules that protect data or money are enforced on the side the user cannot change (server, database), never only in the client.

## Technology
- Use current stable versions with long support. Check the real current version instead of relying on memory.
- First the platform and the framework, then an established library, and own code last.
- **NEVER** implement own cryptography, password storage or session handling.
- **NEVER** use pre-release versions in production without approval.

## Public interfaces (API, events, file formats)
- Describe them in a machine-readable form where one exists (OpenAPI, JSON Schema, Protocol Buffers).
- A released interface stays compatible: add, do not rename or remove. A breaking change gets a new version and a transition period agreed with the user.
- Validate every input at the boundary. Errors have a stable code, a clear message and the right status, without internal details.
- Lists are always paged and have a maximum size.
- Operations that may be repeated, such as payments or webhooks, are idempotent.

## Failure
- Every call over a network has a timeout. Retry only what is safe to repeat, a limited number of times, with growing pauses.
- Decide for every external dependency what happens when it is unavailable, and write it into `main/workflow`.
- Never swallow an error silently. Never leave half-written data: use transactions, or write to a temporary place and swap.
- Long work runs in the background, can be interrupted and can be started again without damage.

## Performance
- State the expected size (users, records, files, requests) in the project file and design for it, not for more.
- Measure before optimizing, and record the measurement that justifies an unusual solution.
- **NEVER** load an unlimited amount of data into memory.

## Observability
- Structured logs with time, level, component and an identifier that connects the entries of one request.
- A running system has a health check, and somebody is notified about failures that need action.
- What must not be logged: `main/privacy`.

## Diagrams
- SVG as text, readable in light and dark themes, with a title. One diagram answers one question.
- A diagram never contains information that is missing in the text, and is updated in the same task.

# Build logic

How source code becomes a tested and deliverable artifact.

- One documented command builds the project from a clean copy, and one runs all checks (`dev/local-deployment`, `main/qa`).
- **Reproducible:** exact versions, lock files committed, base images and CI actions fixed to a version or digest. The same source gives the same result on every computer.
- Versions are declared in one place. **NEVER** edit generated files or lock files by hand.
- Shared build settings are written once and reused, not copied between modules.
- Update dependencies deliberately: one logical group per change, tests passing, never mixed with a feature.
- Before adding a dependency, state its purpose, licence, maintenance state, size and the alternatives, and get approval.
- Compiler and linter warnings are fixed, not suppressed. A necessary suppression is as narrow as possible and has a comment with the reason.

## Configuration
- Everything that differs between environments, or may change without a change of behaviour, is configuration: addresses, limits, time spans, prices, feature switches.
- Code reads configuration in one place, checks it at the start and stops with a clear message if a required value is missing or invalid.
- An example file lists every key with a safe sample value (for example `.env.example`). Update it in the same task as the key.
- Secrets: `main/security`.

## Continuous integration
- CI runs the same commands as the developer, not a second definition of the checks.
- Its rights are minimal: read-only by default, and no secrets for code from outside contributors.
- **NEVER** let a workflow push to the main branch, merge or approve, unless the project file permits it.
- Workflows that cost money or publish something start only by hand.

# Security

Applies to every kind of project. The project file names what must be protected, from whom, and which measures exist. Keep "built" and "desired" clearly apart.

## Secrets
- **NEVER** put a password, key, token or certificate into code, documentation, tests, logs, prompts, commit messages or the browser.
- Secrets come from the environment or a secret store. Local files with secrets are in `.gitignore`. Separate secrets for development and production.
- **NEVER** print the value of a secret, not even to check it; check only its presence.
- A secret that was committed or displayed counts as leaked: tell the user at once, so that it is replaced. Deleting the line is not enough.

## Input
- Everything from outside is untrusted: users, files, other systems, the database content they wrote, and the output of AI models.
- Validate type, length, range and format on the server, against what is allowed rather than what is forbidden.
- Never build SQL, shell commands, HTML, paths or queries by joining text; use parameters, escaping functions and safe APIs.
- Files: limit size, count and unpacked size, check the real type, generate the stored name, and store outside the public folder. Parsers of untrusted files run with minimal rights.
- Addresses supplied from outside are fetched only if they are on an allowed list; internal addresses are blocked.
- Cells in exported spreadsheets are protected against formula injection.

## Access
- Refuse by default. Every request is checked on the server for login **and** for the right to this particular record.
- Every account, key, container and process gets only the rights it needs.
- Passwords are stored with a current password hashing function of the framework. Login attempts and expensive operations are limited.
- Sessions: secure, HTTP-only cookies or the secure storage of the platform; they end after logout and a password change.

## Operation
- Encrypted connections everywhere outside one computer. **NEVER** switch off certificate checks.
- Production has no debug mode, default passwords, sample accounts or detailed error pages.
- Dependencies are scanned for known vulnerabilities before every release (`main/release`).
- A weakness found during other work is reported to the user, and is not published in an issue or commit message before it is fixed.

# Privacy

These are technical rules, not legal advice. Which laws apply is decided by the user.

- Collect only the data the product needs. Each kind of personal data has a purpose, a place, a retention period and a way to be deleted.
- **Data inventory:** the project file lists every category of stored personal data. A task that adds, changes or removes one updates the inventory in the same task.
- **NEVER** send personal data to a third party (analytics, crash reports, AI providers, maps, fonts) without the user's approval and an entry in the inventory.
- **NEVER** write personal data, passwords, tokens or content created by users into logs, file names, addresses (URLs), error reports or notifications.
- **NEVER** use real personal data for development, tests, screenshots or examples (`synthetic-datasets`).
- Deleting really deletes, including files, search indexes and caches. Backups follow a documented period.
- Tell the user when a change affects the privacy policy, consent texts or declarations in an app store. Legal texts are prepared as drafts only and checked by a person.

# Release

- **NEVER** release, deploy, publish or change a version number unless the user asks for it.
- Versions follow Semantic Versioning unless the platform requires something else.
- `CHANGELOG.md` in the format of *Keep a Changelog*: every change visible to users gets an entry in the same task, in words users understand.
- Before a release: all checks pass on exactly the released commit, dependencies and licences are scanned, and every finding is decided by the user.
- The released artifact is the one that was tested, not built again.
- Every release has a written way back. Database changes are compatible with the previous version, so that going back is possible (`data`).
- Signing keys and store accounts belong to the user. **NEVER** read, create or change them.
- After a deployment, check that the system works and report the result.

# UI

Applies to web, mobile and desktop interfaces, and as far as it makes sense to command-line tools.

- Every screen has defined states: loading, empty, content, error and, where relevant, offline and no permission.
- Every action gives feedback at once. An action that takes longer shows progress, cannot be started twice by accident and can be cancelled where possible.
- Entered data is not lost by an error, going back, rotation or an expired session.
- Destructive actions ask for confirmation and name what will be lost, or can be undone.
- Error messages say what happened and what the user can do, without technical details or blame.
- Colours, spacing, fonts and components come from one shared definition. Use an existing component before creating a new one.
- **Accessibility:** WCAG 2.2 level AA for the web and the equivalent platform guidelines elsewhere: keyboard and screen reader, visible focus, contrast, text enlargement, no information by colour alone.
- Layouts work from the smallest supported screen up, with long translations and, if the project needs it, from right to left.
- All texts follow `i18n-l10n`.
- Third-party names appear only as plain text and never suggest a partnership. Logos need approval.
- A visible change is checked by looking at the result, not only by tests.

# QA

The project file lists the exact commands. The **quick check** (format, static analysis, unit tests) runs after every change and takes a few minutes at most; the **full check** runs before a release and at the end of large tasks.

## Tests
- Test behaviour, not the internal structure. Most tests are fast and small, fewer cover several components, and a few cover the whole system along its most important paths.
- Always covered: calculations, money, rights, validation, data migrations, deletion, and what happens on failure.
- Tests are independent of each other, of their order, of the current time, of the network and of chance (fixed seed).
- Use the real database engine where its behaviour matters. Replace only what is outside the project.
- **NEVER** change, skip or delete a test, or loosen an expected value, only to make it pass. If the test is wrong, explain why.
- **NEVER** write code that recognizes a test situation in order to pass.
- An unstable test is a defect: find the cause; do not repeat it until it passes.
- Tests never call paid services or production systems. Such checks run only on the user's request.

## Results
- Report real results, including weak ones and checks that could not run.
- A failure that existed before the task is reported, not silently fixed or ignored.
- Coverage shows what was forgotten; it is not a goal by itself. Required numbers, if any, are in the project file.

# Workflow

Describes how the components work together over time, from installation to removal, in numbered steps that a person without programming knowledge can follow. It complements `main/architecture`, which describes the parts.

- **Contents:** who does what; installation and first start; the main processes step by step; background work; what happens when a part fails; daily operation; update; backup and restore; removal.
- For each step: which component acts, what it checks, and what is stored.
- Update it when the order of events or the behaviour on failure changes. Settings and limits are only linked.
