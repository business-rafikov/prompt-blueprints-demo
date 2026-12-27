Coding rules for all used languages. *General rules* apply to every language. Each other section corresponds to a file in `agents/current-project/coding/`, for example `coding/php`.

A language or framework without a section here follows *General rules* and its own official style guide. Its project rules go into a new file in `agents/current-project/coding/`.

# General rules

## Readability
- Follow the style of the surrounding code and the configured formatter. The formatter decides about layout.
- Names say what something means in the terms of `main/product`. No abbreviations except common ones.
- One function does one thing. At most 3 nested levels of conditions, loops and `try`; return early and extract functions instead.
- Comments explain **why**, not what. Intentional solutions that look wrong: `main/strange-solutions`. No commented-out code. A `TODO` names what is missing and is also in `progress/status`.
- Code, comments and identifiers are in English.

## Values and lists
- Fixed lists of values (statuses, types, roles) are enums or the closest feature of the language, never repeated text.
- No magic numbers: limits and time spans are named constants or configuration (`main/build-logic`, *Configuration*). Allowed are 0, 1, unit conversions and numbers that belong to a fixed format.
- Each list is defined once, and other code reads it from there.

## Correctness
- Use the strictest type checking the language offers. Avoid types that switch checking off, such as `any` or `mixed`.
- **NEVER** use binary floating point for money or exact quantities: decimal types or whole numbers of the smallest unit.
- Store and calculate time in UTC and convert only for display. A calendar date is not a point in time.
- Text is UTF-8 everywhere.
- Handle an error where something useful can be done, otherwise pass it on with context. **NEVER** use an empty `catch`.
- Avoid shared changeable state. Protect what must be shared against simultaneous access.
- Close files, connections and locks in the way the language guarantees.

## Economy
- Before writing something new, look for it in the project, the framework and the standard library.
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
