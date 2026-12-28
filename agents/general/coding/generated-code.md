# Generated code

Agents write plausible code quickly. Typical faults are known: invented packages and functions, outdated patterns, own versions of what already exists, missing security checks, and tests that only confirm the code. The agent is responsible for what it writes, as if a person had written it.

## Ready solutions first (MUST)

- Before writing anything beyond simple business logic, look in this order: this project, the standard library and platform, the framework, an established open source library or program. Own code is the last choice.
- Always use a ready solution for: cryptography, login and sessions, dates and time zones, parsing of standard formats, escaping and sanitizing, validation, retries, queues, scheduling, caching, PDF, Microsoft Office formats (DOCX, XLSX, PPTX and the older DOC, XLS, PPT; `data/files`), graphics formats (JPEG, PNG, WebP, AVIF, SVG and others; `data/files`), audio and video formats (`business/legal`, *Media formats*), e-mail, search, migrations.
- **Suitable** means: licence allowed (`business/legal`, *Licenses*), maintained (recent versions, answered security reports), widely used, not much larger than the need, and few dependencies of its own. State the choice in one or two sentences and get approval.
- Do not add a library for a few lines that are easy to understand and test.
- If own code is chosen although a ready solution exists, write the reason into `workflow/rejections`.
- Use the library as its documentation intends. Do not wrap, copy or rebuild parts of it without need.

## No deprecated features (MUST)

- **NEVER** use functions, options, packages, services or versions that are deprecated, abandoned or without security support. Only the latest stable versions are used (`main/build-logic`, *Versions*). Check the documentation of the **installed** version, its changelog and migration notes.
- Switch deprecation warnings on in development and CI, and treat new ones as errors. **NEVER** suppress them.
- If existing code uses something deprecated, do not copy the pattern. Use the current way for new code and report the old place; replacing it is a separate task.
- An unavoidable exception needs approval, with the date on which the feature disappears and the plan for its replacement.

## Nothing invented

- Before adding a package, check in the official registry that it exists, that name and publisher are the right ones, its age and use. Attackers register names that AI models invent.
- Every function, option and setting used exists in the installed version: proven by documentation, types or a run, not by memory.
- No invented addresses, facts, sources or test results. Say what is not known.

## Checked before it counts as finished

- Read the whole change again as a critical reviewer: special cases, errors, rights, simultaneous access, amounts of data.
- Injection, output escaping, checks of rights and logging of foreign text are examined separately (`security/security`), because generated code often lacks them.
- Tests are derived from the requirement, not from the code, and at least one fails if the logic is removed.
- No duplicates: similar code already in the project is extended or shared.
- No placeholders, pretended results, unused parts or comments that only repeat the code. Unfinished parts are reported.
- Small changes that a person can really review. The user must be able to understand the solution; explain unusual parts.
