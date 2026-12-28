# General rules

Apply to every language and framework. Before writing code, read `coding/generated-code` too.

## Standards

- **MUST:** every language and framework is used as its official standard, style guide and documentation for the installed version prescribe. The files in this area only add our decisions. General rules on standards: `main/standards`.
- This also applies to a language, framework or library **without** a file here: find its official guide first, name it in a new project file of the same kind (*Where the rules are*), and follow it.
- **MUST:** a formatter and a linter with the official or widely accepted rule set enforce the standard, in CI too (`dev/automatic-checks`). Deviations are written in the configuration with a reason.
- Use the structure of folders, names and extension points that the framework intends. Do not work around it or rebuild parts of it.
- The official security and production checklist of the framework is worked through before the first release.
- If the existing code deviates from the standard, new code follows the standard as far as both can stand together in one file; report the difference instead of rewriting everything.

| Language or framework | Official source |
|---|---|
| JavaScript | ECMAScript, MDN |
| TypeScript | TypeScript Handbook, recommended rules of typescript-eslint |
| Every language and framework with a file in this area | Named in that file |
| SQL | Documentation of the exact database and version |
| Swift | Swift API Design Guidelines, Human Interface Guidelines of Apple |
| Java, Rust, C# | Java language and API documentation; Rust API Guidelines; .NET coding conventions of Microsoft |
| HTML, CSS | WHATWG, W3C (`main/standards`, *Web*) |

## Where the rules are

| Topic | Content |
|---|---|
| `coding/<language>` | The language itself, its security, build and checks. Its last section names the frameworks and libraries |
| `coding/frameworks/<name>` | One framework per file, with the libraries made only for it. A framework determines the structure of the application |
| `coding/cms/<name>` | One content management system per file. The site is built inside a finished product, with its extensions |
| `coding/libs/<language>` | The usual libraries of one language that do not depend on a framework, in one table. `python-data-science` is a file of its own because of its many rules |

- **Read** the language, then the framework or content management system used, then the libraries the task touches. Do not open files of other frameworks.
- **Nothing is in two of the subfolders.** React and Vue count as frameworks here, although React calls itself a library.
- A library that needs more than its row gets a file of its own, `coding/libs/<name>`, and the row links to it.

## Frameworks and libraries

**MUST: code that uses a framework or library keeps the standards of that framework or library**, not only those of the language. A developer who knows the framework must find everything where they expect it.

- The files list usual frameworks and libraries. This is not a permission: each new one still needs approval (`AGENTS.md`), and nobody has to use one from the list.
- **Before writing,** read the official guide of the installed major version. Examples for older versions, which are frequent in the memory of an agent, are not used.
- **Structure and names:** folders, classes, files, tables and routes as the framework expects them. New parts are created with its own generator where one exists.
- **Its own means first** for routing, validation, database, login, rights, templates, configuration, queues, cache, translation and tests. No second library for the same purpose.
- **Extend only at the intended points:** events, middleware, plugins, services, hooks. **NEVER** change files of the framework or in `vendor/`, `node_modules/` or `site-packages/`.
- **Its formatter, linter and rule set** run in CI: for example Pint, Larastan, `eslint-plugin-vue`, `eslint-plugin-react-hooks`, `angular-eslint`.
- **Order when they differ:** the project's decision, the framework, the language. Example: Yii 2, Laravel and Django have rules of their own that add to PSR and PEP 8.
- Do not carry habits from one framework to another, for example patterns of React into Vue or of Laravel into Symfony.
- A framework without an entry is treated the same way: find its guide and write it into the project file.
- **Check at the end:** would a maintainer of the framework accept this code in an example application?

## Readability

- Follow the style of the surrounding code and the configured formatter. The formatter decides about layout.
- One function does one thing. At most 3 nested levels of conditions, loops and `try`; return early and extract functions instead.
- **NEVER** pack unreadable text into one line or constant. Long definitions get one item per line, in groups.
- Comments explain **why**, not what. Intentional solutions that look wrong: `workflow/strange-solutions`. No commented-out code. A `TODO` names what is missing and is also in `workflow/progress`.
- Code, comments and identifiers are in English.

## Names

Names say what something means in the terms of `business/product`: one word for one thing in code, UI and documents. No abbreviations except common ones. The writing (`camelCase`, `snake_case`) follows the language.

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
- An exception needs the user's approval, is limited to one place, and is explained in `workflow/strange-solutions`.

## Commands that change data

- They have a trial mode that only shows what would happen; it is the default for dangerous ones.
- They write a log with time, person, parameters and number of changed records, and keep it for a fixed time.
- They work in transactions or steps that can be undone, stop at the first unexpected result, and can be repeated without damage.
- They work in portions and can continue after an interruption.
- All use one shared template, created with the first command.

## Size

- Agree on a limit of lines per class or file in the project file (starting value: 500). Above it, new code goes into a new unit, and splitting is proposed.
- Small improvements within the touched functions belong to the task; larger ones are recorded in `workflow/progress` and proposed (`workflow/maintenance`, *Refactoring*).

## Economy

- No code for imagined future needs, no layer with a single trivial use, no unused parameters.
- Remove code that a change makes unused. Other dead code is only reported.
- **NEVER** copy code from outside without checking its licence (`business/legal`, *Licenses*).
