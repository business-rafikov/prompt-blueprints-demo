# QA

Quality assurance: which tests exist, how they are written, and what must be true before work counts as finished. Standards and checklists: `qa/standards`. Which program runs what: `dev/automatic-checks`. Audits: `dev/auditing`.

## The two checks

| Check | Content | When | Time |
|---|---|---|---|
| **Quick check** | Format, types, static analysis, unit tests, secrets, rules of the project | After every change, before every commit or push | At most 5 minutes; if it takes longer, move slow tests to the full check |
| **Full check** | Quick check, tests with real databases, interfaces, whole system, accessibility, limits of performance, weaknesses of dependencies | At the end of large tasks, before merging in team mode, before every release | At most 30 minutes |

- The project file lists the exact commands. One command starts each check, with the same result on every computer.
- Checks that cost money, need a device or attack a system are in neither of them. They run only on the user's request (`business/financing`, `dev/scanners`).

## Before building

- **Conditions for acceptance** are agreed before the code: 3 to 10 sentences that can be answered with yes or no, in the description of the feature (`features/general-rules`). Pattern: *situation, action, expected result*.
- They include what must **not** happen: foreign data visible, booked twice, lost after an interruption.
- Each condition is covered by at least one test, or is named as "tried by hand".
- If a requirement cannot be tested, it is not clear enough: ask.

## Which tests for which risk

The most effort goes where an error costs the most, not where testing is easiest.

| Kind | Proves | Amount | Remark |
|---|---|---|---|
| **Static analysis, types** | Whole classes of errors are absent | Everything | Cheapest; strictest setting |
| **Unit tests** | Rules, calculations, special cases | Many, milliseconds each | Without network, files and clock |
| **Tests with real parts** (*integration*) | Queries, transactions, migrations, files, queues | Some for each part | Same product and version of the database as production, in a container |
| **Contract tests** | Two sides understand the interface in the same way | Each interface | `main/api`, *Tests* |
| **Whole system** (*end to end*) | The most important ways of the users work | Few, 5 to 20 | Slow and sensitive; not for special cases |
| **Properties with random values** | Rules that always apply: there and back gives the same, sum stays the same | For calculations, converters, parsers | Store the seed, so that a failure can be repeated |
| **Comparison with a stored result** (*snapshot*) | Output has not changed unintentionally | Rarely, small | A changed result is read, never accepted unseen |
| **Appearance** | Layout, dark display, languages | Important screens | Same browser and fonts, small tolerance |
| **Accessibility** | See `main/accessibility`, *Tests* | Each screen | |
| **Security** | Rights with a second user, hostile input | Each function with rights | `security/security` |
| **By hand, exploring** | What nobody thought of | Before a release | With a goal, a time limit and notes |

**Always covered:** calculations, money, rights, validation, migrations of data, deletion, repeated and simultaneous requests, and what happens on failure.

## Writing good tests

- **Test behaviour, not the internal structure.** A change of the structure without a change of behaviour breaks no test.
- One test proves one thing, and its name is a sentence: `refuses_withdrawal_when_balance_is_too_low`. Three parts: prepare, act, check.
- **Derived from the requirement, not from the code.** A test that calculates its expected value in the same way as the code proves nothing: write the expected value down.
- **Each test has failed once:** for a new function, break the code on purpose; for a corrected error, first write the test that shows it.
- Special cases systematically: empty, one, many, largest, just below and above a limit, negative, missing, twice, wrong type, very long, other script, right to left, emoji, 29 February, change of the clock, end of the month.
- **Independent** of each other, of their order, of the current time, of the network and of chance (fixed seed). Each one creates its own data.
- No waiting for fixed times (`sleep`): wait for the condition, with a limit.
- Replace only what is outside the project (*mock*, *fake*). An imitation that is simpler than reality hides errors: it is compared with the real system regularly (contract test).
- Messages of a failure say what was expected, what came, and with which data.
- Code of tests follows the same rules as other code (`coding/general-rules`), but may repeat itself if it is easier to read.

## Test data

- Only invented data (`data/synthetic-datasets`), **NEVER** copies from production.
- Small builders create valid records with sensible standard values; the test states only what matters for it.
- Tests with a database clean up by rolling back the transaction or with a database of their own for each run.
- Accounts for tests exist for each role, and for a second customer.

## Browser and app tests

- Elements are searched as a person finds them: by role, label and text. A `data-testid` only if this is impossible; never by classes or position.
- Each test logs in through a prepared session, except the test of the login itself.
- On failure: picture, trace and log are kept, without secrets and for a short time.
- Browsers and devices according to the project file (`main/ui`), at least one Chromium, WebKit and Firefox each, a small and a large display.
- Apps: start after an update with old data, interruption by a call, rotation, no network, slow network, refused permissions, little memory, change of language and font size. Demo profile: `main/mobile`, *Tests*.

## Migrations of data

- Each migration is tried with realistic amounts and with old, damaged and empty data, measured, repeated and undone.
- Before and after: number of records and important sums are equal.

## Load and failure

Before high load is expected (first release, season, campaign), and after large changes of the architecture:

- **Load:** expected peak and twice as much, with a realistic mixture and amount of data. **Endurance:** hours under usual load finds memory that is not released. **Beyond the limit:** the system refuses in an orderly way and recovers.
- **Failure:** stopped service, slow network, full disk, expired certificate, database changes over. The expected behaviour stands in `workflow/workflow`.
- Goals and measuring: `main/performance`. Tools and approval: `dev/scanners`.

## Corrected errors

1. Repeat the error reliably. If this fails, say so; do not guess.
2. Write a test that shows it.
3. Correct the **cause,** and search for the same mistake in other places.
4. The test stays for ever and names the number of the report, if there is one.

## Forbidden

- **NEVER** change, skip or delete a test, or loosen an expected value, only to make it pass. If the test is wrong, explain why, and let the user confirm it.
- **NEVER** write code that recognizes a test situation in order to pass, and no test without a check.
- **NEVER** repeat an unstable test until it passes. It is a defect: find the cause. If it must be switched off meanwhile, then with the user's approval, a reason and a date.
- **NEVER** call paid services or production systems in ordinary tests. Such tests run only on the user's request and within the budget (`business/financing`).

## Coverage

- Coverage shows what was forgotten; it is not a goal by itself. 100 % with weak checks proves less than 70 % with good ones.
- Starting value for new code: 80 % of the branches; for money, rights and calculation all branches. Other values are in the project file.
- **Do the tests notice errors?** For the most important parts, a program changes the code on purpose (*mutation testing*, for example Stryker, PIT, mutmut) and counts how many changes are found. Occasionally, not with every run.

## Results

- Report real results, including weak ones and checks that could not run. "Works" is said only of what was tried, together with how.
- Every recorded result has a date and says what was tested, on which version. After a change that affects it, it is repeated or marked as outdated.
- A failure that existed before the task is reported, not silently fixed or ignored.
- The default configuration is tested, not only the one used during development. If that is impossible, for example because it costs money, imitate the outside part and name the gap.
- If a part is limited to the most important tests (demo, early stage), the project file names what is not covered.

## Checklist before the end of a task

- [ ] All conditions for acceptance are fulfilled, each with its proof
- [ ] New and changed behaviour has tests that have failed once
- [ ] The quick check passes, after large tasks the full check
- [ ] Every changed screen was looked at, in the smallest and largest size, light and dark
- [ ] Error, empty state and missing rights were tried, not only the good case
- [ ] No warnings, outputs for debugging, switched-off tests or `TODO` without an entry
- [ ] What was not tested is named in the report
