# Maintenance

For systems in operation: taking over, examining, changing and repairing them. New features follow the usual topics.

## Taking over an existing system

1. Collect: addresses, access, repositories, documents, issue tracker, contacts, known problems from users, management and technicians.
2. Start it locally and document each step (`dev/local-deployment`).
3. Read before changing. Unusual solutions can have a reason: ask, then `main/strange-solutions`.
4. Report the 5 to 20 most important problems with severity, probability, effect on the business and how much of the system is affected, and propose stages for improvement.

## Special audits

In addition to the looped audit (`main/qa`), when the user asks or once a year:

| Audit | Main questions |
|---|---|
| Security | `main/standards`, *Security checklists*; threat model still correct? Also test and staging systems |
| Stability | Highest load, limits, bottlenecks, alarms, retention of logs, load test |
| Data | Lost, doubled or contradictory records; repairs by hand; where is delay allowed? |
| Legacy | Unused parts, outdated technology, knowledge of only one person; for each part: rebuild, isolate or keep, with cost and risk |
| Documentation | Minimum below present and correct? No secrets in it? |

## Minimum documentation

Local installation; release and way back; main requirements and limits; manual test of the main functions; restoring after a failure; places of logs; list of external services and where their access is kept (never the secrets); contacts; earlier emergencies and their solution. If something is missing, this comes before other improvements.

## Large changes and migrations

Moving data or servers, a new main version, scaling, connecting a large external system:

1. Goal and limits in numbers. Successful **restoring** of a fresh backup.
2. Build the new system beside the old one. Users are switched in groups, starting with a small one, at a time of low load.
3. Describe the way back, and until when it exists. For large amounts of data, going back is often impossible: prepare tools that find and solve contradictions between old and new.
4. Try it with a realistic copy (without real personal data) and measure the duration.
5. List of success criteria, responsible people with substitutes, information for users.
6. Remove the old system only after an agreed period and with approval.

## Emergencies

Follow the order of NIST SP 800-61 Rev. 3 and the instructions in `main/infrastructure`:

1. Limit the damage first (switch off the feature, go back, isolate). Secure traces before restarting or deleting.
2. **NEVER** experiment on production data. Repairs of data are a tested script with a trial mode (`coding/general-rules`, *Commands that change data*), after a backup and with approval.
3. Search the cause from outside to inside: DNS and certificate, network, entry, application, database, external service; and compare with the last changes.
4. Afterwards a report without blame: times, effect, cause, what helped, measures with a responsible person. Each measure is a task, and the same fault gets a test or alarm.

Two frequent cases:

- **Data seems lost:** before restoring, check whether it is hidden (interface, rights, filter, soft deletion, version, cache, delayed copy) or really deleted (job, trigger, cascade, deletion for data protection, transaction rolled back).
- **Data is doubled:** check double clicks, repeated requests and events, and joins in queries. Correct the cause; `DISTINCT` only hides it.

## Refactoring

- Behaviour stays the same and is covered by tests before the change. Separate commits from features.
- Small improvements while working on a place; large ones are planned and approved.
- Temporary solutions, feature switches and old versions have an end date and are removed.

## Regular work

| How often | What |
|---|---|
| Continuously | Alarms, security announcements of the technologies used |
| Weekly | Updates of images and dependencies, failed jobs |
| Monthly | Restore a backup, costs, growth of data, expiring domains and contracts |
| Every quarter | Documentation against reality, old feature switches |
| Every half-year | Rights and accounts, exercise for an emergency |
