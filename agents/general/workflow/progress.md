# Progress

Rules for the state of the work, `agents/current/workflow/progress.md`, and for the overview `agents/current/README.md`. They let a new session continue the work without the memory of the previous one. Small independent tasks do not need the first one. A team that uses an issue tracker names it in the project file and does not keep a second list here.

## Status

`agents/current/workflow/progress.md`, with the present state only.

- Read it at the start of a multi-step task. Update it at the end, and after every finished step of a long one.
- **Contents:** as in `agents/templates/workflow/progress.md`.
- At most about one page. Remove what is settled; git keeps the history.
- Honest: known defects, missed goals and unchecked parts are listed as such.
- The status of the steps of the first version is only in `dev/initial-build-sequence`; link to it.
- Files of their own, `workflow/plan-<short title>.md`, only for a large task whose notes would not fit, one per task. They are deleted when it is finished, after lasting knowledge has moved to its topic.
- Regular reports about progress are separate files that keep the history: `dev/auditing`, *Reports*.
- If the file contradicts the code or git, believe the code and correct the file.

## Overview

`agents/current/README.md`. **Goal: whoever knows nothing about the project understands its whole situation in five minutes**, without opening another file. Its place and name never change, so that people and other documents can link to it.

### Content

The order is fixed, the most important comes first. No heading is left out; without content it says "none".

| Part | Content |
|---|---|
| **Situation at a glance** | Date, overall state, and 3 to 6 sentences: what works, what does not, the greatest danger, whether the schedule and the costs are kept, the next step |
| **Most critical issues** | At most 10, the worst first |
| **Waiting for the user** | Decisions and actions only the user can take, with what they block |
| **State by area** | One mark and one sentence for each area |
| **The project** | Purpose, users, stage, components, addresses, contacts |
| **Main documentation** | Links by question |
| **Latest audits** | `dev/auditing`, *Overview* |

### Most critical issues

- **All sources are compared:** open findings of every audit, *Open problems* in `workflow/progress`, serious defects in the issue tracker, alarms and emergencies, exceeded limits of costs, dates that endanger the project, law changes that are due, and risks without a responsible person.
- **Order:** first what is already causing damage, then the severity (`dev/auditing`, *Rules for all audits*), then the nearest date. Danger for people, money, personal data or the legal position comes before inconvenience.
- Each entry says in plain words **what happens to the user or the business**, not only the technical cause, and who does what next. "Nobody" is written if nobody is responsible.
- If there are more than 10, the number of the others is stated. Critical ones are **never** left out: if there are more than 10 of them, all are listed.
- An entry disappears only when the solution was checked, or when the user accepted the risk (`workflow/approvals`). An accepted critical risk remains visible as "accepted".
- **Weaknesses that are not fixed yet:** in a public repository only number, area and severity (`dev/auditing`, *Reports*).

### Honest marks

- 🔴 **critical:** damage is occurring or likely, or a release is blocked. 🟡 **needs attention:** an open high finding, a missed goal, an overdue audit. 🟢 **in order:** examined, and nothing of this kind is open. ⚪ **not examined:** nobody has looked.
- **NEVER** mark something green that was not examined, or because nothing is known.
- The overall state is never better than the worst examined area, and names the areas that nobody has examined. There are no exceptions, not even before a presentation.
- The word always stands beside the colour, because colours alone cannot be read by everybody (`main/ui`).

### Keeping it up to date

- **MUST:** update it in the same task as every audit, progress report, release and emergency, at the end of every multi-step task, and as soon as a critical issue appears or is solved.
- Every update renews the date, and **the text is written anew** instead of adding sentences. If the date is older than 30 days, the agent says so at the start of a multi-step task and offers to update it.
- **Readable in five minutes:** about 800 words without the tables of audits and documents. What does not fit belongs in the linked document.
- It is a **summary, not a second home:** facts come from the linked documents. If they differ, the document is right and this page is corrected.
- Language for people without technical knowledge: abbreviations and internal names are explained or avoided.
- **Links** are relative and lead to existing files only; a document gets its link in the task that creates it. Until then the row says "not created yet", and rows for areas that do not apply are deleted. A check proves that the links work (`dev/automatic-checks`).
- No secrets, personal data or confidential prices. Contacts are roles or official addresses, not private ones.
