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
- Tests never call paid services or production systems. Such checks run only on the user's request and within the budget (`main/financing`).
- The default configuration is tested, not only the one used during development. If that is impossible, for example because it costs money, imitate the outside part and name the gap in the project file.

## Audits

**MUST:** after every major step, run a looped audit of quality, standards, security and documentation. The step is finished only when a complete round finds nothing new.

- **Major step:** a step of `dev/initial-build-sequence`, a new feature or component, or a large refactoring. Small tasks need only the usual checks.
- **Scope:** everything the step changed and everything that depends on it. The whole project is audited after the last step of the build sequence, before the first release, and when the user asks.

| Area | What is examined |
|---|---|
| Quality | Every changed file is read again: errors, special cases, coding rules, duplicates of ready solutions, deprecated features, missing tests, cost and limits. All checks run |
| Standards | Requirements of the checklists in `main/standards` that the step touches; official guides of the languages and frameworks used |
| Security | `main/security`, `main/privacy`, `main/containers`, `main/kubernetes`, `main/operating-system`, `main/infrastructure` and `legal/licenses`; vulnerabilities of dependencies; secrets, for the whole project also in the git history; hostile, very large, empty and interrupted input against the running system |
| Documentation | Documents match the real behaviour, are complete, do not repeat or contradict each other, and all links work |

**The loop**

1. Examine all four areas and list the findings.
2. Correct them, with a test where possible. The rule itself is the permission for corrections within the scope of the step.
3. Run the checks and begin again with 1, because corrections cause new mistakes. Each round reads the files anew instead of relying on the round before.
4. End when a round finds nothing new in any area.

- **Not corrected without asking:** findings whose correction needs approval (`AGENTS.md`, section 3), changes the agreed behaviour, or lies outside the scope. They are collected, reported to the user and listed in `progress/status`; they do not keep the loop running.
- After 5 rounds that still bring new findings, stop and report: the solution probably has a deeper problem. The step then counts as unfinished.
- **NEVER** end the loop early, or make a finding seem smaller, to finish the step. If an area could not be examined, say so.
- The project file records the date, the scope, the number of rounds and each important finding with its effect. Weaknesses that are not fixed yet: `main/security`, *Operation*.
- When the user asks only for a report, nothing is corrected.
- An audit by an agent does not replace an external one. Say so when reporting.

## Results

- Report real results, including weak ones and checks that could not run.
- Every recorded result has a date and says what was tested. After a change that affects it, it is repeated or marked as outdated.
- A failure that existed before the task is reported, not silently fixed or ignored.
- If a part is limited to the most important tests (small project, early stage), the project file names what is not covered.
- Coverage shows what was forgotten; it is not a goal by itself. Required numbers, if any, are in the project file.
