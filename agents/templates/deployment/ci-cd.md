# CI/CD

- **Platform, runners:** <service; runners of the provider or own ones, reason>
- **Definition:** <files>
- **Settings outside of files:** <protected branches, environments, approvals; set by the user on date>
- **Automatic delivery permitted for:** <none | development, testing; row in `workflow/approvals`>
- **Who approves production:** <role>

## Runs

| Workflow | Starts when | Content, command | Time limit | Rights, secrets (names only) |
|---|---|---|---|---|
| Quick check | <every change> | <command> | <minutes> | <read only> |
| Full check | <when> | <command> | <minutes> | <rights> |
| Delivery | <by hand> | <command> | <minutes> | <rights, environment> |

## Actions and tools of others

| Name | Purpose | Version, commit | Approved on |
|---|---|---|---|

## Delivery

| Environment | Address | Way (canary, blue/green, stages) | Observation and limits for the automatic way back | Way back: command, last tried on |
|---|---|---|---|---|

- **Artifacts:** <place, naming, signature, period for keeping>
