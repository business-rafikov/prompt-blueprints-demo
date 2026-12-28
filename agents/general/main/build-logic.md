# Build logic

How source code becomes a tested and deliverable artifact.

- One documented command builds the project from a clean copy, and one runs all checks (`dev/local-deployment`, `main/qa`).
- **Reproducible:** exact versions, lock files committed, base images and CI actions fixed to a version or digest. The same source gives the same result on every computer.
- Which versions are allowed: *Versions* below. They are declared in one place. **NEVER** edit generated files or lock files by hand.
- Shared build settings are written once and reused, not copied between modules.
- Container images: `main/containers`.
- Update dependencies deliberately: one logical group per change, tests passing, never mixed with a feature.
- Before adding a dependency, state its purpose, licence, maintenance state, size and the alternatives, and get approval.
- Compiler and linter warnings are fixed, not suppressed. A necessary suppression is as narrow as possible and has a comment with the reason.

## Versions

**MUST: only the latest stable version** of everything that comes from outside: programming language and its standard library, framework, library, tool, database, server, base image, CI action, SDK of a provider.

- **Latest stable** means the newest release that its maker recommends for production. If the maker has a line with long support (LTS), as for Node.js, Java or Ubuntu, it is the newest LTS with all corrections (`main/operating-system`). **NEVER** alpha, beta, release candidate, nightly or preview.
- **Look it up, never remember it:** the knowledge of an agent is older than the current versions. Before adding or updating, ask the official registry or the page of the maker, and name the version found and the date in the report.
- **Built-in functions too:** use the current functions of the language and its standard library, not the old ones that they replaced (`coding/generated-code`, *No deprecated features (MUST)*), and set the language level to the installed version.
- "Latest" is the rule for choosing. The chosen version is then written down exactly and locked. **NEVER** write `latest`, `*` or an open range.
- **Existing projects:** corrections of security at once (`main/operating-system` states the periods), small updates at least monthly, a new major version as a planned task with its migration notes (`dev/planning`). An automatic tool proposes updates.
- **New releases are a risk too:** attackers publish infected versions of well-known packages. Wait a few days before taking a new version, except for a correction of security, and state the number of days in the project file.
- **Exception:** another part does not yet work with the latest version. Then the newest version that fits and still receives security updates, with the user's approval, and with reason and date of the next check in the project file.

## Configuration

- Everything that differs between environments, or may change without a change of behaviour, is configuration: addresses, limits, time spans, prices, feature switches.
- Code reads configuration in one place, checks it at the start and stops with a clear message if a required value is missing or invalid.
- One configuration file per topic, named after it, and no collective file. Entries of the same kind that are long, such as languages, get one file each.
- **Measured values**, such as thresholds for recognition, are kept apart from ordinary settings, with a note on how they were measured. Changing one means measuring again.
- `.env` and properties files, differences between environments, values in browser and app: `main/environment`.

## Continuous integration

- What is checked at which level: `dev/automatic-checks`.
- CI runs the same commands as the developer, not a second definition of the checks.
- Its rights are minimal: read-only by default, and no secrets for code from outside contributors.
- OWASP Top 10 CI/CD Security Risks (`main/standards`). Actions of others are fixed to the complete commit. Code from outside never runs with secrets or on own runners.
- **NEVER** let a workflow push to the main branch, merge or approve, unless the project file permits it.
- Workflows that cost money or publish something start only by hand. Exceptions: the usual checks within the chosen budget (`main/financing`), and permitted deployment to development and testing (`deployment/cloud`).
