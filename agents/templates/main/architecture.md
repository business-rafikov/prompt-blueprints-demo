# Architecture

## Technology

| Area | Choice and version | Reason or decision |
|---|---|---|
| <language, framework, database, hosting> | <version> | <reason> |

## Components

- **Stage** (`main/architecture`, *From modules to microservices*): <1 to 4, since date; next stage only if ...>
- **Check of the borders between modules:** <program, command>

| Component | Folder | Responsibility | May depend on | Own data (schema, database) | Reached by | Instances |
|---|---|---|---|---|---|---|
| <name> | <path> | <one sentence> | <components> | <name> | <local or remote proxy, events> | <number, or "in the application"> |

## External services

| Service | Used for | When unavailable |
|---|---|---|
| <name> | <purpose> | <behaviour> |

## Consistency of data

| Data | Correct at once or delay allowed | What the user sees meanwhile |
|---|---|---|

## Expected size

<users, records, files, requests, response time>
