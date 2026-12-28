# Audit: technical debt, <scope>

- **Date:** <date>
- **Examined version:** <commit or release>
- **Result:** <in one or two sentences: does the debt grow or shrink, and where does it hurt most>
- **Open findings:** <number critical / high / medium / low>

## Measured values

| Value | Last report | Now | Measured with |
|---|---|---|---|
| Duplicated code | <%> | <%> | <tool> |
| Parts above the limit for complexity | <number> | <number> | <tool> |
| Test coverage | <%> | <%> | <tool> |
| Suppressed checks and skipped tests | <number> | <number> | <tool> |
| `TODO` and `FIXME` | <number> | <number> | <tool> |
| Dependencies behind the latest main version | <number> | <number> | <tool> |

## Debts

Sorted by benefit: what costs much to keep and little to remove comes first.

| # | Place and debt | Area | Since | Severity | Cost of keeping, with proof | Cost of removing | Proposal | Decision of the user |
|---|---|---|---|---|---|---|---|---|
| 1 | <what and where> | <area> | <date or version> | <critical, high, medium, low> | <effect; changes and defects in 12 months> | <small, medium, large; risk> | <remove now, with the next change, plan, accept until date> | <open, or decision and date> |

- **Further debts, not listed:** <number for each area>

## Debts of the last report

| Debt | What became of it |
|---|---|

## Not examined

- <part, and why>

## Scans by the user

These scans were **not** part of the audit. Only the user starts them (`dev/auditing`, *Manual scanners*).

| Scanner | Finds in addition | Effect | Command and target | Last run |
|---|---|---|---|---|
| <name> | <what> | <local, looks only, attacks> | <command> | <date or "never"> |

## Decisions needed from the user

- <question>
