# Security

Applies to every kind of project. The project file names what must be protected, from whom, and which measures exist. Keep "built" and "desired" clearly apart.

**MUST:** fulfil all requirements that apply from the checklists in `main/standards`, *Security checklists*. The rules below are our decisions and the points most often forgotten; they do not replace the checklists.

## Threat model

- Before building a feature that touches login, rights, money, personal data, files or a new external system, answer in the project file: What are we building? What can go wrong? What do we do about it? Was it enough?
- Draw the data flows with the borders between trusted and untrusted parts, and go through STRIDE at each border (false identity, manipulation, denial, disclosure, overload, higher rights).
- For each threat: reduce, avoid, transfer or accept. The user accepts a remaining risk, not the agent.
- Include misuse of correct functions: mass registration, buying up stock, trying vouchers, reading everything through search.

## Secrets

- **NEVER** put a password, key, token or certificate into code, documentation, tests, logs, prompts, commit messages or the browser.
- In production, secrets come from a secret store or protected files (ASVS level 2); in development from local files or environment variables. Local files with secrets are in `.gitignore`. Separate secrets for development and production.
- **NEVER** print the value of a secret, not even to check it; check only its presence.
- A secret that was committed or displayed counts as leaked: tell the user at once, so that it is revoked and replaced. Deleting the line is not enough.
- Secrets are created with the random generator for cryptography, are different for each purpose, and can be replaced without interruption (old and new valid for a short time).

## Input

- Everything from outside is untrusted: users, files, other systems, the database content they wrote, and the output of AI models.
- Validate type, length, range and format on the server, against what is allowed rather than what is forbidden.
- Only named fields are taken over from a request into a record (allowed list), never the whole request. Otherwise users can set their own role.
- Foreign data is never deserialized into arbitrary objects (`pickle`, PHP `unserialize`, Java serialization, unsafe YAML): use JSON with a schema.
- Never build SQL, shell commands, HTML, paths or queries by joining text; use parameters, escaping functions and safe APIs.
- Files: limit size, count and unpacked size, check the real type, generate the stored name, and store outside the public folder. Parsers of untrusted files run with minimal rights, in a process of their own with a time limit and without keys, so that a damaged file stops only itself.
- Addresses supplied from outside are fetched only if they are on an allowed list; internal addresses are blocked, checked after name resolution and after every redirect.
- Cells in exported spreadsheets are protected against formula injection.
- A backup or import file is untrusted input too: restoring it must not be able to run programs.
- Libraries in C or C++ called directly from another language have no safety net: only from fixed places, and their declarations are compared after every update.

## Access

- Refuse by default. Every request is checked on the server for login **and** for the right to this particular record and field. Load records together with the owner (`WHERE id = :id AND owner_id = :user`). Tests try the access with a second user.
- Rights are defined in one place: roles first, rules by attributes only if roles are not sufficient. Hiding a button is not protection.
- Every account, key, container and process gets only the rights it needs.
- Expensive operations and attempts are limited per account **and** per address.

### Login

Sources: NIST SP 800-63B-4, OWASP sheets on authentication and sessions.

- Use an established service or the framework, never an own invention. Prefer passkeys (WebAuthn) or login through a known provider.
- **A second factor or a passkey is required for everyone** (ASVS level 2). A login with a password alone is an exception for a small risk, approved by the user; never for administrators or money. No codes by SMS, no security questions.
- Passwords: at least 15 characters, or 8 with a second factor; at least 64 permitted; all characters; no rules for composition; no regular change without a reason; compared with lists of known passwords; pasting is permitted. Stored with the current function of the framework (Argon2id).
- Messages and response times do not reveal whether an account exists: at login, registration and password reset.
- The most important changes (password, e-mail, payment, second factor) ask for the login again and inform the user.

### Sessions and tokens

- Cookie: `__Host-` prefix, `Secure`, `HttpOnly`, `SameSite=Lax` or `Strict`. **NEVER** tokens in `localStorage`, `sessionStorage` or addresses. Apps use the secure storage of the platform.
- New identifier after login and every change of rights. End on the server after logout, password change, inactivity and a maximum time, and when the account is blocked. Users see their active sessions and can end them.
- JWT (RFC 8725): fixed algorithm, check of signature, issuer, receiver and expiry; short life; no confidential content; refresh tokens are replaced at every use and can be revoked.
- OAuth (RFC 9700): authorization code with PKCE, exact redirect addresses, no implicit flow.

## Web

Follow MDN and OWASP (`main/standards`, *Web*). Send on every response:

| Header | Value |
|---|---|
| `Content-Security-Policy` | Strict, with nonce or hash: `script-src 'nonce-…' 'strict-dynamic'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'`. First try with `Content-Security-Policy-Report-Only`. No `unsafe-inline` or `unsafe-eval` for scripts |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains`, after all subdomains use HTTPS; begin with a short time |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` or stricter |
| `Permissions-Policy` | Switch off what is not used |
| `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy` | `same-origin`, looser only with a reason |
| `Cache-Control` | `no-store` for confidential answers |

- **CSRF:** protection of the framework is on. `GET` never changes anything. Also check `Sec-Fetch-Site` or `Origin`. `SameSite` alone is not sufficient.
- **CORS:** only named origins; never reflect the origin or combine `*` with login.
- Links to foreign pages in a new window use `rel="noopener"`. Foreign content is in an `iframe` with `sandbox`.
- Confidential data is not left in browser storage, and is removed at logout.

## APIs

- OWASP API Security Top 10. The answer contains only fields the receiver needs and may see: never return whole database records.
- Limits for size, page length, depth and cost of queries, also in GraphQL. Introspection and test tools are off in production if the API is not public.
- A list of all APIs and versions exists; old ones are switched off.
- **Webhooks:** check signature and time on the raw content, answer quickly, process later and only once (`data/transactions`).
- Answers of foreign systems are untrusted input too.

## Operation

- Encrypted connections everywhere outside one computer: `main/infrastructure`, *Encryption, domains and delivery*. **NEVER** switch off certificate checks.
- Containers: `main/containers`. Servers and packages: `main/operating-system`. Network, accounts, backups: `main/infrastructure`.
- Production has no debug mode, default passwords, sample accounts, detailed error pages, listing of folders or reachable `.git` folder.
- Dependencies are scanned for known vulnerabilities before every release (`main/release`).
- Every failure leads to the safe state: if a check of rights cannot run, the answer is no. Errors do not reveal internal details.
- **Encryption:** use the high-level functions of an established library with current methods (AES-256-GCM, ChaCha20-Poly1305), and keep keys apart from data.
- Unfinished functions are behind a switch that is off on the server too, not only hidden.
- Test and staging systems are protected like production and contain no real data.
- The public web address has a `/.well-known/security.txt` (RFC 9116), if the user agrees.
- A weakness found during other work is reported to the user, and is not published in an issue or commit message before it is fixed.
