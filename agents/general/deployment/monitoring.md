# Monitoring

How to see that the running system is healthy, and who acts if not. Based on the *four golden signals* of Google's [SRE books](https://sre.google/books/), [OpenTelemetry](https://opentelemetry.io/docs/) and the [Prometheus practices](https://prometheus.io/docs/practices/).

## Healthy system

- Agree with the user what "healthy" means, in numbers: availability, response time, correct data, speed of recovery. Write it as goals (SLO) in the project file.
- Everything outside these goals is found by monitoring, not by users.

## What is measured

- **Requests:** number, errors, duration, and how full the narrowest resource is. Successful and failed requests separately.
- **Resources:** processor, memory, disk, inodes, connections, queues, certificates that expire, backups.
- **Business:** successful orders, payments, registrations; sudden drop or rise; violated rules (`data/transactions`); differences in money.
- **Security:** failed logins, refused rights, new administrators, changed configuration (`environment/infrastructure`, *Monitoring and emergencies*).
- **Background jobs:** time of the last success.
- Durations as percentiles (p95, p99), never only as an average.
- Names with unit (`_seconds`, `_bytes`, `_total`). Labels only with few possible values: never user numbers, e-mail addresses or complete addresses of pages.

## Tracing and logs

- **MUST: own code is measured only with OpenTelemetry** (or the interface of the framework that feeds it), so that the system behind it can be changed. The header `traceparent` (W3C Trace Context) goes through all components, queues and jobs too.
- Every log entry is one structured record (JSON) with time in UTC, level, component, event and trace identifier. Foreign text is a field, never part of the message, so that nobody can forge entries.
- **Always logged:** login and failure, refused rights, invalid input in unusual numbers, actions of administrators, changes of rights and configuration.
- **Never logged:** secrets and personal data (`security/security`, *Secrets*; `security/privacy`). Also check what libraries collect by themselves.
- **Audit log separate** from the technical log: unchangeable, own rights, own retention period.
- Logs go to standard output and from there to one central place. State retention and maximum size; a full disk must not stop the system.
- If there are very many traces, keep a sample, but all with errors.

## Choice of tools

| Task | Usual choice, permissive licence | Others |
|---|---|---|
| Measuring in the code, transport | **OpenTelemetry** (Apache-2.0) | – |
| Metrics and alarms | **Prometheus**, Alertmanager (Apache-2.0) | VictoriaMetrics, Thanos (Apache-2.0); Mimir (AGPL) |
| Traces | **Jaeger** (Apache-2.0) | Tempo (AGPL) |
| Logs | **VictoriaLogs**, OpenSearch (Apache-2.0) | Loki (AGPL) |
| Display | Perses, OpenSearch Dashboards (Apache-2.0) | **Grafana** (AGPL), the most widespread one |
| Errors in the program with details | GlitchTip (MIT) | Sentry on the own server: licence FSL forbids competing products, therefore not without an exception |
| View from outside | Blackbox Exporter (Apache-2.0), Uptime Kuma (MIT) | Service of a provider, also as protection against failure of the own location |
| Servers and network devices, ready to use | – | Zabbix (AGPL), Netdata (GPL) |

- **AGPL and GPL** only as unmodified separate programs and after asking (`business/legal`, *Licenses*).
- **Start small:** metrics, alarms, logs and the view from outside first. Traces as soon as a request passes several components. In a single cloud its own service is often sufficient (`deployment/cloud`).
- A service of a foreign provider receives addresses, errors and often personal data: approval, contract and place of storage (`security/data-protection`), and a limit for costs (`business/financing`), because prices depend on the amount.
- Displays, alarms and settings of all tools are files in version control and are installed from there, not clicked together.
- **The monitoring runs separately from what it watches,** and never stops the product: sending is asynchronous, with a limited buffer, and drops data when it is full.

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

## OpenTelemetry

State in December 2026: traces, metrics and logs are stable; **profiles are still in an early state** and not for important use. The state per language differs: check the [overview](https://opentelemetry.io/docs/languages/).

### In the code

- First the automatic measuring for framework, database and HTTP, then few own spans for business steps. A span for every function costs much and says little.
- **Libraries use only the API, the application the SDK.** The SDK is started once, before everything else, and closed on shutdown so that the last data is sent.
- Always set `service.name`, `service.version`, `service.instance.id` and `deployment.environment.name`.
- **Names come from the [semantic conventions](https://opentelemetry.io/docs/specs/semconv/),** not from own invention. Those for HTTP and databases are stable; those for messages and AI still change: fix the version, and rename in one place.
- Name of a span with few different values: `GET /orders/{id}`, never with the real number. Details are attributes.
- Errors: set the status **and** record the exception. An expected refusal (404, wrong input) is not an error of the server.
- Context is passed on in queues and background jobs by hand if the library does not do it. For a message processed much later, a *link* is better than a parent.
- `traceparent` and *baggage* from outside are foreign input: at the public border start a new trace or only link it. **Baggage goes to all called systems, also foreign ones:** nothing confidential in it.
- Settings through the standard variables `OTEL_…` (`environment/environment`). In tests, an exporter in memory checks important spans and metrics.

### Collector

Programs send to a Collector and not directly to the systems behind it. There, sending, repetition, filtering and secrets are in one place.

```yaml
# excerpt; needs the distribution "contrib" or an own one with these parts
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318
processors:
  memory_limiter:            # always first
    check_interval: 1s
    limit_percentage: 75
    spike_limit_percentage: 20
  attributes/private:
    actions:
      - { key: user.email, action: delete }
      - { key: http.request.header.authorization, action: delete }
exporters:
  otlp_http:
    endpoint: https://collector.internal:4318
    sending_queue:
      storage: file_storage  # extension: survives a restart
      batch: {}
```

- Own distribution with only the needed parts (*builder*), because every part can have gaps. Check the state (*stable*, *beta*, *alpha*) of each.
- Receivers listen on the internal address, with TLS and login between machines. `pprof` and `zpages` never publicly.
- Removing personal data here is the **second** protection; the first is not to record it.
- **Choosing by result** (*tail sampling*: all errors, all slow ones, some percent of the rest) needs all spans of a trace in the same Collector: distribute by trace identifier. Calculate metrics **before** choosing, otherwise they are wrong.
- The Collector itself is watched: refused, dropped and waiting data.

## Prometheus

Apache-2.0. For metrics and alarms, **not** for invoices or complete lists: values are taken at intervals, and gaps are normal. Long periods and number of series: `data/time-series`.

### Measuring

- Names follow the official [rules](https://prometheus.io/docs/practices/naming/). Counters only rise, end with `_total`, and are read with `rate()` or `increase()`, never as raw value. First `rate()`, then `sum()`.
- Durations as a histogram. **Percentiles of several servers are never averaged:** add the buckets, then `histogram_quantile()`. Native histograms (`scrape_native_histograms`) need no chosen limits; for classic ones, one limit lies exactly at the goal.
- Every label combination is a series of its own. `sample_limit` and `label_limit` per source stop an explosion.
- Interval usually 15 to 60 seconds; the window of `rate()` is at least four times as long.
- Short jobs write the **time of the last success**; Pushgateway only for these, because it keeps old values forever.
- **OTLP or being asked (*scrape*)**, not both for the same value. For OTLP: `--web.enable-otlp-receiver`, a window for late values (`out_of_order_time_window`), and only few attributes as labels (`promote_resource_attributes`). With OTLP `up` is missing: watch for absent data in another way.
- Ready exporters: `node_exporter` for servers, those for the database, queue and Kubernetes used.

### Rules and alarms

```yaml
- alert: OrdersFailing
  expr: |
    sum(rate(http_requests_total{service="orders", status=~"5.."}[5m]))
      / sum(rate(http_requests_total{service="orders"}[5m])) > 0.01
  for: 5m
  labels:
    severity: page
  annotations:
    summary: "More than 1 % of the orders fail"
    runbook_url: "https://docs.example.com/runbooks/orders-failing"
- alert: OrdersNotMeasured
  expr: absent(up{job="orders"} == 1)
  for: 5m
```

- **No data gives no alarm:** for everything important a second rule with `absent()`.
- For goals, alarms on the use of permitted errors in two windows (for example 1 hour and 5 minutes), see the [SRE workbook](https://sre.google/workbook/alerting-on-slos/).
- `promtool check config`, `promtool check rules` and `promtool test rules` run in the automatic checks.
- **Alertmanager:** group by service, so that one failure is one message; suppress following alarms (*inhibition*); silence only with an end and a reason. Two or more servers for high availability.
- **An alarm that always fires** (*Watchdog*) goes to an independent service, which reports when it is missing. Try the complete way to the telephone regularly.

### Operation

- **No login by default:** internal network, TLS and login with `--web.config.file` or a proxy. `--web.enable-admin-api` and `--web.enable-lifecycle` stay off. `/metrics` of the own programs is not public, because it reveals structure and numbers.
- Limit storage by time **and** size (`storage.tsdb.retention`). Local storage is one copy: for safety run two equal servers, and for long periods *remote write* to a second system.
- The newest version, or a version with long support, which receives only important corrections. Experimental switches are not for production.

## Grafana, Loki, Tempo, Mimir

- All AGPL-3.0; the collecting program Alloy is Apache-2.0. **Promtail has received no corrections since March 2026:** use Alloy or the OpenTelemetry Collector.
- Grafana: change the standard password, no anonymous access, login through the central identity service, few administrators. **Whoever may view a data source can send it any query:** give it an account that only reads, and separate confidential sources.
- Displays: first page with the four signals per service, from there to details, from the metric to the trace (*exemplars*) and to the log through the trace identifier. Units, limits and time zone are visible. Colours are not the only sign (`main/ui`).
- **Loki:** labels only for few fixed values (service, environment, level). Trace identifier, user or address belong in the content or in the additional structured fields of the entry, never in labels.
- Several customers: `X-Scope-OrgID` is not a login. A proxy in front sets it after checking.

## Jaeger

- Apache-2.0. Only version 2, which is built on the OpenTelemetry Collector; the old client libraries are replaced by OpenTelemetry.
- Storage in memory only for development; otherwise OpenSearch or Cassandra, with automatic deletion. The display has no login of its own: a proxy with login.

## Errors with details

For Sentry, GlitchTip and similar.

- They collect more than expected: request, headers, cookies, local variables, address. Switch off sending personal data, remove secret fields **in the program** before sending, and check a real report.
- Each report has version and environment; source maps are uploaded but not public (`security/security`).
- Same errors are grouped, with a limit per minute, so that an error in a loop does not use up the amount.
- In browsers and apps: only with the legal basis (`security/privacy`), and recordings of the screen (*replay*) only with hidden contents and approval.
