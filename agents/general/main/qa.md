# QA

The project file lists the exact commands. The **quick check** (format, static analysis, unit tests) runs after every change and takes a few minutes at most; the **full check** runs before a release and at the end of large tasks.

## Tests

- Test behaviour, not the internal structure. Most tests are fast and small, fewer cover several components, and a few cover the whole system along its most important paths.
- Always covered: calculations, money, rights, validation, data migrations, deletion, and what happens on failure.
- Tests are independent of each other, of their order, of the current time, of the network and of chance (fixed seed).
- Use the real database engine where its behaviour matters. Replace only what is outside the project.
- **NEVER** change, skip or delete a test, or loosen an expected value, only to make it pass. If the test is wrong, explain why.
- **NEVER** write code that recognizes a test situation in order to pass.
- Interfaces between separately delivered services have contract tests, for the old and the new version.
- Before high load is expected (first release, season, campaign): load test with realistic data, and test of failures (service stopped, slow network, full disk).
- An unstable test is a defect: find the cause; do not repeat it until it passes.
- Tests never call paid services or production systems. Such checks run only on the user's request and within the budget (`business/financing`).
- The default configuration is tested, not only the one used during development. If that is impossible, for example because it costs money, imitate the outside part and name the gap in the project file.

## Results

- Report real results, including weak ones and checks that could not run.
- Every recorded result has a date and says what was tested. After a change that affects it, it is repeated or marked as outdated.
- A failure that existed before the task is reported, not silently fixed or ignored.
- If a part is limited to the most important tests (small project, early stage), the project file names what is not covered.
- Coverage shows what was forgotten; it is not a goal by itself. Required numbers, if any, are in the project file.
