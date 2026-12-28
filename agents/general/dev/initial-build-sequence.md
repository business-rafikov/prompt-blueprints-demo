# Initial build sequence

Sequence of development steps on initial stage of project evolution when all can be planned in large portions.

- It is a one-time plan for the first complete version. Later work consists of ordinary tasks and is not added to it.
- **Order:** first a plan without code, then a thin version that works from end to end with the riskiest part, then one capability after another, and last the audit of the whole project and the performance. Security, tests, documentation and translations belong to every step, not to the end.
- Each step has a number, a goal, the components it touches, a result that can be checked, and a status. It is small enough to be reviewed.
- **NEVER** start a step, or prepare code for a later one, without a direct command from the user that names it, or an approved large run that contains it. Finishing a step does not authorize the next one.
- At the end of a step, update its status and move open points to the step where they will be solved.
- Every step ends with the looped audit (`dev/auditing`, *Looped audit*). Only then is its status "done".
- After the last step, the file is marked as completed and is no longer used for planning.
