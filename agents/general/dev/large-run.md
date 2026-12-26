# Large run

A large run is a long portion of work that the agent plans with the user at the start and then carries out unattended, for example overnight. All questions are asked before the work starts, so the run is not interrupted. The rules are the same in local and cloud sessions, except for commits (*Running*).

## Starting a run
- A run starts when the user writes "Continue build sequence" without naming a step, "large run" or "night session", or gives a task and says it is to run unattended.
- Starting a run starts only its planning. Nothing is implemented before the user approves the plan.

## Planning (the user is present)
1. **State:** read `progress/status`, `dev/initial-build-sequence` when the run continues it, and `git status`.
2. **Scope:** propose what fits into the available time or usage limit: the steps and their numbered substeps in order, each with a short goal, the optional substeps done only if time allows, and what remains for a later run. The scope is always called an estimate, because the agent cannot see the user's remaining usage.
3. **Questions, all at once:** everything the run will need: unclear requirements, the plans that `AGENTS.md` requires, new dependencies, permissions or tools, costs, and every expected conflict with a rule.
4. **Approval:** ask the user to approve the whole list.

## The approval
The approved list is the direct command for every step it names and the approval of every plan and answer in it. It covers nothing else.

## Running (unattended)
- **Substeps end consistent:** after each substep the quick check (`main/qa`) passes, the documentation is updated and the status is recorded. A run that is cut off then leaves finished work and a status the next run can start from.
- **Commits:** in a local session nothing is committed; all substeps stay in the working tree. In a cloud session each finished substep is committed and pushed to the task branch of the run.
- **Unexpected questions:** the run does not stop and does not guess. The affected substep is skipped and recorded with its question, and the run continues with the substeps that do not depend on it. It stops early only when no substep can continue.
- **Repeated failure:** after three different unsuccessful attempts at the same problem, treat it like an unexpected question.
- **Never in a run:** anything that needs an approval not given in the planning.

## End of the run
- The run ends when the approved scope is done. The agent never starts the next step or any other work on its own.
- **Report:** as at the end of every task, and also: what was skipped and why, the questions collected during the run, and a commit message per substep (local session) or the pull request (cloud session).
