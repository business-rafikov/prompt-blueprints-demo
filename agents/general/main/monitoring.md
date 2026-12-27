# Monitoring

How to see that the running system is healthy, and who acts if not. Based on the *four golden signals* of Google's [SRE books](https://sre.google/books/), [OpenTelemetry](https://opentelemetry.io/docs/) and the [Prometheus practices](https://prometheus.io/docs/practices/).

## Healthy system

- Agree with the user what "healthy" means, in numbers: availability, response time, correct data, speed of recovery. Write it as goals (SLO) in the project file.
- Everything outside these goals is found by monitoring, not by users.

## What is measured

- **Requests:** number, errors, duration, and how full the narrowest resource is. Successful and failed requests separately.
- **Resources:** processor, memory, disk, inodes, connections, queues, certificates that expire, backups.
- **Business:** successful orders, payments, registrations; sudden drop or rise; violated rules (`data/transactions`); differences in money.
- **Security:** failed logins, refused rights, new administrators, changed configuration (`main/infrastructure`, *Monitoring and emergencies*).
- **Background jobs:** time of the last success.
- Durations as percentiles (p95, p99), never only as an average.
- Names with unit (`_seconds`, `_bytes`, `_total`). Labels only with few possible values: never user numbers, e-mail addresses or complete addresses of pages.

## Tracing and logs

- OpenTelemetry for traces, metrics and logs. The header `traceparent` (W3C Trace Context) goes through all components, queues and jobs too.
- Every log entry is one structured record (JSON) with time in UTC, level, component, event and trace identifier. Foreign text is a field, never part of the message, so that nobody can forge entries.
- **Always logged:** login and failure, refused rights, invalid input in unusual numbers, actions of administrators, changes of rights and configuration.
- **Never logged:** secrets and personal data (`main/security`, *Secrets*; `main/privacy`). Also check what libraries collect by themselves.
- **Audit log separate** from the technical log: unchangeable, own rights, own retention period.
- Logs go to standard output and from there to one central place. State retention and maximum size; a full disk must not stop the system.
- If there are very many traces, keep a sample, but all with errors.

## Alarms

- An alarm means: a person must do something now. Everything else is a report or a display.
- Alarm on what users feel (errors, slowness), at the edge of the system, and on what will soon stop it (disk, certificate, backup). Based on metrics, not on searching logs.
- Prefer alarms that measure how fast the permitted errors are used up. Otherwise the value must be exceeded for some minutes.
- Every alarm has a responsible person, a level, and a link to instructions. Alarms that are ignored are corrected or removed.
- The monitoring itself is monitored from outside, from several regions if users are spread.

## Starting values

Only a starting point: measure for some weeks, then agree on own values. Between the two columns lies the range for a warning.

| Measured value | Healthy | Critical |
|---|---|---|
| Successful requests | ≥ 99.95 % | < 99.5 % |
| Duration p95 / p99 | ≤ 0.5 s / ≤ 1.2 s | > 2 s / > 5 s |
| Server errors (5xx) | < 0.1 % | > 1 % |
| Load compared with the tested maximum | ≤ 60 % | > 85 % |
| Processor | < 65 % | > 85 % |
| Memory, disk, inodes | ≤ 70 % | > 90 % |
| Database queries p95 | ≤ 0.1 s | > 1 s |
| Used connections of the database | ≤ 60 % | > 90 % |
| Delay of replication | ≤ 1 s | > 30 s |
| Oldest waiting message | ≤ 30 s | > 10 min |
| Successful business operations | ≥ 99.5 % | < 98 % |
| Violated rules, differences in money | 0 | > 0 |
