# Build logic

How source code becomes a tested and deliverable artifact.

- One documented command builds the project from a clean copy, and one runs all checks (`dev/local-deployment`, `main/qa`).
- **Reproducible:** exact versions, lock files committed, base images and CI actions fixed to a version or digest. The same source gives the same result on every computer.
- Versions are declared in one place. **NEVER** edit generated files or lock files by hand.
- Shared build settings are written once and reused, not copied between modules.
- Container images: `main/containers`.
- Update dependencies deliberately: one logical group per change, tests passing, never mixed with a feature.
- Before adding a dependency, state its purpose, licence, maintenance state, size and the alternatives, and get approval.
- Compiler and linter warnings are fixed, not suppressed. A necessary suppression is as narrow as possible and has a comment with the reason.

## Configuration

- Everything that differs between environments, or may change without a change of behaviour, is configuration: addresses, limits, time spans, prices, feature switches.
- Code reads configuration in one place, checks it at the start and stops with a clear message if a required value is missing or invalid.
- One configuration file per topic, named after it, and no collective file. Entries of the same kind that are long, such as languages, get one file each.
- **Measured values**, such as thresholds for recognition, are kept apart from ordinary settings, with a note on how they were measured. Changing one means measuring again.
- An example file lists every key with a safe sample value (for example `.env.example`). Update it in the same task as the key.
- Not in container images: the same image runs in every environment.
- Settings are layered: defaults in the code, file per environment, environment variables. No complete copies.
- Secrets: `main/security`.

## Continuous integration

- What is checked at which level: `dev/automatic-checks`.
- CI runs the same commands as the developer, not a second definition of the checks.
- Its rights are minimal: read-only by default, and no secrets for code from outside contributors.
- OWASP Top 10 CI/CD Security Risks (`main/standards`). Actions of others are fixed to the complete commit. Code from outside never runs with secrets or on own runners.
- **NEVER** let a workflow push to the main branch, merge or approve, unless the project file permits it.
- Workflows that cost money or publish something start only by hand. Exceptions: the usual checks within the chosen budget (`main/financing`), and permitted deployment to development and testing (`deployment/cloud`).
