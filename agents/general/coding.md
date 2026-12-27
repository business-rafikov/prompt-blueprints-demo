Coding rules for all used languages. *General rules* apply to every language. Each other section corresponds to a file in `agents/current-project/coding/`, for example `coding/php`.

A language or framework without a section here follows *General rules* and its own official style guide. Its project rules go into a new file in `agents/current-project/coding/`.

# General rules

## Readability
- Follow the style of the surrounding code and the configured formatter. The formatter decides about layout.
- One function does one thing. At most 3 nested levels of conditions, loops and `try`; return early and extract functions instead.
- **NEVER** pack unreadable text into one line or constant. Long definitions get one item per line, in groups.
- Comments explain **why**, not what. Intentional solutions that look wrong: `main/strange-solutions`. No commented-out code. A `TODO` names what is missing and is also in `progress/status`.
- Code, comments and identifiers are in English.

## Names
Names say what something means in the terms of `main/product`: one word for one thing in code, UI and documents. No abbreviations except common ones. The writing (`camelCase`, `snake_case`) follows the language.

**Functions and methods** begin with a verb that says what happens, also in tests and scripts:

| What it does | Begins with | Example |
|---|---|---|
| Returns something that exists | `get`, `find` (may find nothing), `fetch`, `read` | `getPrices`, `findSupplier` |
| Works out or makes something and returns it | The exact verb: `calculate`, `create`, `parse`, `convert`, `format` | `calculateCost` |
| Stores or changes something | `save`, `set`, `add`, `update`, `remove` | `saveAnswer` |
| Answers yes or no | `is`, `has`, `can`, or a verb such as `reads` | `isFree`, `readsDocuments` |

- A function that stores something **and** returns a value says both: `answerAndSave`.
- No noun alone (`price`), and no word that can be misread (`recordQuestion`: a record, or to record?).

**Booleans** read like a statement: `isScan`, `has_sources`. This applies to variables, parameters, properties, database columns, configuration keys and fields of interfaces.

- First words: `is`, `has`, `can`, `may`, `must`, `should`, `was`, `in`.
- No negative name (`isNotFree`) if a positive one exists.

**Exceptions:** names that a language, framework, library, provider or platform prescribes or that are its convention, environment variables, options of commands, and names in a released interface or schema, which changes only by the rules for it.

A new naming rule is applied to existing code in a separate `refactor` commit, not as part of another task.

## Values and lists
- Fixed lists of values (statuses, types, roles) are enums or the closest feature of the language, never repeated text.
- No magic numbers: limits and time spans are named constants or configuration (`main/build-logic`, *Configuration*). Allowed are 0, 1, unit conversions and numbers that belong to a fixed format.
- Each list is defined once, and other code reads it from there.
- Code for one language, country, provider or customer is in a class or module of its own, never as a special case in general code.

## Correctness
- Use the strictest type checking the language offers. Avoid types that switch checking off, such as `any` or `mixed`.
- **NEVER** use binary floating point for money or exact quantities: decimal types or whole numbers of the smallest unit.
- Store and calculate time in UTC and convert only for display. A calendar date is not a point in time.
- Text is UTF-8 everywhere.
- Handle an error where something useful can be done, otherwise pass it on with context. **NEVER** use an empty `catch`.
- Avoid shared changeable state. Protect what must be shared against simultaneous access.
- Close files, connections and locks in the way the language guarantees.

## Broken results
- **NEVER** write code that repairs, guesses or partly uses a broken result, such as incomplete JSON or a damaged file. It is an error: reject it with a clear message. Repairs hide the cause and can produce wrong data that looks right.
- Removing surrounding spaces or accepting several documented formats is not a repair.
- An exception needs the user's approval, is limited to one place, and is explained in `main/strange-solutions`.

## Generated code
Agents write plausible code quickly. Typical faults are known: invented packages and functions, outdated patterns, own versions of what already exists, missing security checks, and tests that only confirm the code. The agent is responsible for what it writes, as if a person had written it.

**Ready solutions first (MUST)**
- Before writing anything beyond simple business logic, look in this order: this project, the standard library and platform, the framework, an established open source library or program. Own code is the last choice.
- Always use a ready solution for: cryptography, login and sessions, dates and time zones, parsing of standard formats, escaping and sanitizing, validation, retries, queues, scheduling, caching, PDF, e-mail, search, migrations.
- **Suitable** means: licence allowed (`legal/licenses`), maintained (recent versions, answered security reports), widely used, not much larger than the need, and few dependencies of its own. State the choice in one or two sentences and get approval.
- Do not add a library for a few lines that are easy to understand and test.
- If own code is chosen although a ready solution exists, write the reason into `main/rejections`.
- Use the library as its documentation intends. Do not wrap, copy or rebuild parts of it without need.

**No deprecated features (MUST)**
- **NEVER** use functions, options, packages, services or versions that are deprecated, abandoned or without security support. The knowledge of an agent is older than the current versions: check the documentation of the **installed** version, its changelog and migration notes.
- Switch deprecation warnings on in development and CI, and treat new ones as errors. **NEVER** suppress them.
- If existing code uses something deprecated, do not copy the pattern. Use the current way for new code and report the old place; replacing it is a separate task.
- An unavoidable exception needs approval, with the date on which the feature disappears and the plan for its replacement.

**Nothing invented**
- Before adding a package, check in the official registry that it exists, that name and publisher are the right ones, its age and use. Attackers register names that AI models invent.
- Every function, option and setting used exists in the installed version: proven by documentation, types or a run, not by memory.
- No invented addresses, facts, sources or test results. Say what is not known.

**Checked before it counts as finished**
- Read the whole change again as a critical reviewer: special cases, errors, rights, simultaneous access, amounts of data.
- Injection, output escaping, checks of rights and logging of foreign text are examined separately (`main/security`), because generated code often lacks them.
- Tests are derived from the requirement, not from the code, and at least one fails if the logic is removed.
- No duplicates: similar code already in the project is extended or shared.
- No placeholders, pretended results, unused parts or comments that only repeat the code. Unfinished parts are reported.
- Small changes that a person can really review. The user must be able to understand the solution; explain unusual parts.

## Economy
- No code for imagined future needs, no layer with a single trivial use, no unused parameters.
- Remove code that a change makes unused. Other dead code is only reported.
- **NEVER** copy code from outside without checking its licence (`legal/licenses`).

# PHP

- PER Coding Style, `declare(strict_types=1)` in every file, types for all parameters, results and properties.
- A version of PHP that still receives security updates. Use its features: enums, `readonly`, `match`, constructor promotion.
- Composer with a committed `composer.lock`; PSR-4 autoloading.
- Static analysis with PHPStan or Psalm at the highest level the project can hold; it never goes down.
- With a framework, use its own means for validation, database, queues, mail and escaping. Raw SQL only where they are not enough, with a comment.
- Prepared statements always; output is escaped by the template engine.
- Never `eval`, `extract`, `unserialize` on foreign data, or `@` to hide errors. Compare with `===`.

# Python

- PEP 8, enforced by a formatter and linter (for example Ruff). Type hints on all public functions, checked by mypy or Pyright.
- A supported version of Python, an isolated environment, `pyproject.toml` and a lock file.
- `pathlib` for paths, `with` for resources, `dataclass` or a validation library for structured data, `Decimal` for money.
- Always give `encoding="utf-8"` when opening text files, and use time zone aware `datetime`.
- No changeable default arguments, no bare `except:`, no `import *`.
- `subprocess` with a list of arguments, never `shell=True` with foreign input. No `pickle` or unsafe YAML loading of foreign data.
- `logging` instead of `print` outside command-line output.

# Javascript

- New projects use TypeScript. Plain JavaScript only in small scripts or existing code, checked with JSDoc types where useful.
- ES modules, `const` by default, `let` when needed, never `var`. Compare with `===`.
- ESLint and a formatter; one package manager with a committed lock file.
- `async`/`await`; every promise is awaited or its error is handled.
- Never `eval`, and never insert foreign text through `innerHTML` or its framework equivalents without sanitizing.
- Everything sent to the browser is public: no secrets, and no check that exists only there.
- Remove listeners, timers and subscriptions when a component disappears.

# TypeScript

The rules for *Javascript* apply too.

- `strict: true`; also `noUncheckedIndexedAccess` in new projects.
- No `any`: use `unknown` and narrow it. `as` and `!` only with a comment explaining why it is safe.
- Data from outside is checked at runtime (schema library); a type alone checks nothing.
- States with alternatives are discriminated unions, with a check that all cases are handled.
- Types shared by client and server come from one source and are generated where possible.

# SQL

Style of queries. Schemas, indexes and migrations: `data`.

- Keywords in upper case, names in `snake_case`, one clause per line in longer queries.
- Values only as parameters. Names of tables and columns that must be variable come from an allowed list.
- List the needed columns; no `SELECT *` in application code.
- Every list has `ORDER BY` with an unambiguous order and a `LIMIT`. For long lists, continue after the last key instead of `OFFSET`.
- `UPDATE` and `DELETE` always have a `WHERE`; if all rows are meant, a comment says so.
- No queries inside loops: join, or load the records in one query.
- Consider `NULL` explicitly in comparisons, `NOT IN` and aggregates.
- Check the execution plan of new queries on large tables with realistic amounts of data.
