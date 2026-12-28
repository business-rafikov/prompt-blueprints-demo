# Large run

A large run is a long portion of work that the agent plans with the user at the start and then carries out unattended, for example overnight. All questions are asked before the work starts, so the run is not interrupted. The rules are the same in local and cloud sessions (`dev/git`), except for commits (*Running*).

It is the usual way to work in the initial development stages of every project, when the steps of `dev/initial-build-sequence` can be planned in large portions. Later, ordinary tasks are the rule and a large run the exception.

## Starting a run

- A run starts when the user writes "Continue build sequence" without naming a step, "large run" or "night session", or gives a task and says it is to run unattended.
- Starting a run starts only its planning. Nothing is implemented before the user approves the plan.

## Planning (the user is present)

1. **State:** read the current state: `dev/initial-build-sequence` (step status and open points) when the run continues the build sequence, `workflow/progress`, and `git status`.
2. **Scope:** propose what fits into one usage window (5 hours, unless the project file says otherwise): the steps and their numbered substeps in order, each with a short goal, the optional substeps done only if time allows, and what remains for a later run. The scope is always called an estimate: the agent cannot see the user's usage. When the user says that part of the window is already used, the scope is reduced accordingly.
3. **Questions, all at once:** ask in one batch everything the run will need: unclear requirements, the plans that `AGENTS.md` requires, new dependencies, permissions or tools, costs, and every expected conflict with a MUST or NEVER rule. Checks that run only on request (`main/qa`), such as tests on a device or with a paid service, are not asked about; they run only when the user includes them in the request.
4. **Approval:** send the whole list as the plan and ask for approval, in the form of `dev/planning`.

## The approval

The approved list is the direct command for every step and phase of the build sequence it names and the approval of every plan and every answer in it. It covers nothing else.

## Running (unattended)

- **Substeps end consistent:** after each substep the quick check (`main/qa`) passes, the documentation and translations are updated, and the step status is recorded. A run cut off by the usage limit then leaves finished work and a status the next run can start from.
- **Audit:** after each step, not after each substep, the looped audit (`dev/auditing`, *Looped audit*) runs before the next step begins. The planning includes time for it.
- **Commits:** in a local session nothing is committed; all substeps stay in the working tree. In a cloud session each finished substep may be committed and pushed, to the main branch in solo mode and to the run's task branch in team mode.
- **Unexpected questions:** the run does not stop and does not guess. The affected substep is skipped and recorded with its question, and the run continues with the substeps that do not depend on it. It stops early only when no substep can continue. Questions on legal, privacy, money, calculation or data-deletion behaviour are never guessed.
- **Repeated failure:** after three different unsuccessful attempts at the same problem, treat it like an unexpected question.
- **Never in a run:** anything that needs an approval not given in the planning: new dependencies, permissions, exceptions from automatic checks, releases, checks on request that the user did not include, or changes of a released database schema.

## End of the run

- The run ends when the approved scope is done. The agent never starts the next step, substep or any other work on its own.
- **Report,** also saved as a file (`dev/auditing`, *Reports*): what was done, what was skipped and why, the results of the audits, the questions collected during the run, what the user must do manually, the changed files, and a suggested commit message per substep (local session), the pushed commits (cloud session in solo mode) or the pull request (cloud session in team mode).
