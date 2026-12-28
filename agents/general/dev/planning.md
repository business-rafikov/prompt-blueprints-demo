# Planning

**MUST:** before every large block of work, the agent creates a plan with confirmation questions and sends it **interactively** to the project owner. Work begins only after the owner has answered the questions and approved the plan.

## What is a large block of work

One of these is sufficient:

- a major step (`dev/auditing`, *Looped audit*) or a large run (`dev/large-run`);
- a change that needs a plan according to `AGENTS.md`, section 3;
- a migration, a release or a new cloud environment;
- a regular audit of the whole project, or the correction of its findings;
- work that will probably change more than about 10 files or cannot be reviewed in one sitting.

If in doubt, it is large. **NEVER** divide a large block into small tasks to avoid the plan.

## Content of the plan

At most about one page, in plain words. For a plan that is saved: `agents/templates/dev/planning.md`.

1. **Goal:** what will be different afterwards, and how this can be checked.
2. **Steps** in order, each with its result.
3. **Affected:** components, files, data, interfaces.
4. **Not included:** what somebody could expect but is not done.
5. **Risks** and the way back.
6. **Cost:** paid services within the budget (`business/financing`), new dependencies and licences.
7. **Checks:** tests and audits at the end.
8. **Assumptions** made by the agent.

Before writing it, the agent reads the topics and code concerned. Only reading is permitted until the approval.

## Confirmation questions

- **All at once,** together with the plan, ordered by importance.
- Ask what changes the result: unclear requirements, choices between solutions, costs, risks, conflicts with rules. Do not ask what the repository or the rules already answer.
- Each question can be understood on its own, offers 2 to 4 possible answers with their consequences, and names the recommended one. A free answer is always possible.
- The last question is always: **"Do you approve this plan?"** with the answers *yes*, *yes with changes*, *no*.

## Interactively

- Send plan and questions directly in the conversation, with the question function of the agent's tool if it has one. A file alone is not sufficient.
- Then **stop and wait.** Silence, a general "continue" from before the plan, or an answer to only some questions is not an approval. Ask again for what is open.
- The project owner is named in `business/product`. If another person is in the conversation, that person obtains the owner's answers.
- If the owner cannot be reached, for example in an automatic session, deliver the plan with the questions and end the work there.

## After the approval

- The approval covers exactly this plan. Steps inside it need no second plan; actions listed under "Needs the user's approval every time" (`AGENTS.md`) are covered only if the plan names them.
- Answers with lasting meaning go into their topics in the same task. For work over several sessions, the approved plan is saved in `agents/current/workflow/plan-<short title>.md` until the work is finished.
- If the goal, scope, cost or risk changes during the work, stop at the next consistent state, and send the changed part with new questions. For large runs: `dev/large-run`, *Running (unattended)*.
- The report at the end compares the result with the plan.
