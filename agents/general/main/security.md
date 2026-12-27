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
- Files: limit size, count and unpacked size, check the real type, generate the stored name, and store outside the public folder. Parsers of untrusted files run with minimal rights, in a process of their own with a time limit and without keys, so that a damaged file stops only itself.
- Addresses supplied from outside are fetched only if they are on an allowed list; internal addresses are blocked.
- Cells in exported spreadsheets are protected against formula injection.
- A backup or import file is untrusted input too: restoring it must not be able to run programs.
- Libraries in C or C++ called directly from another language have no safety net: only from fixed places, and their declarations are compared after every update.

## Access
- Refuse by default. Every request is checked on the server for login **and** for the right to this particular record.
- Every account, key, container and process gets only the rights it needs.
- Passwords are stored with a current password hashing function of the framework. Login attempts and expensive operations are limited.
- Sessions: secure, HTTP-only cookies or the secure storage of the platform; they end after logout and a password change.

## Operation
- Encrypted connections everywhere outside one computer. **NEVER** switch off certificate checks.
- Containers: `main/containers`. Servers and packages: `main/operating-system`. Network, accounts, backups: `main/infrastructure`.
- Production has no debug mode, default passwords, sample accounts or detailed error pages.
- Dependencies are scanned for known vulnerabilities before every release (`main/release`).
- A weakness found during other work is reported to the user, and is not published in an issue or commit message before it is fixed.
