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
- The default configuration is tested, not only the one used during development. If that is impossible, for example because it costs money, imitate the outside part and name the gap in the project file.

## Audits
An audit reads the whole project instead of one change: before the first release, after a large run, and when the user asks.

- **Areas:** security, quality and coding rules, cost and limits, and whether the documents match the code.
- **Contents:** read every file of the area; run all checks; scan dependencies; search for secrets in the whole git history; try hostile, very large, empty and interrupted input against the running system.
- It reports first. Corrections begin only when the user has approved them, for all findings or for a selection.
- After corrections it is repeated until a round finds nothing new, because corrections cause new mistakes.
- The project file records the date, the scope, and each important finding with its effect. Weaknesses that are not fixed yet: `main/security`, *Operation*.
- An audit by an agent does not replace an external one. Say so when reporting.

## Results
- Report real results, including weak ones and checks that could not run.
- Every recorded result has a date and says what was tested. After a change that affects it, it is repeated or marked as outdated.
- A failure that existed before the task is reported, not silently fixed or ignored.
- Coverage shows what was forgotten; it is not a goal by itself. Required numbers, if any, are in the project file.
