# Analytical

Databases that store by column for evaluations over very many rows: reports, statistics, events, logs. Orders, accounts and other changing data stay in `data/sql`.

## General rules

- **When:** evaluations over many millions of rows slow down the main database, although indexes, prepared views and a copy for reading were tried.
- **It is a copy** or a store for events that never change. Name the source of every table, the delay and the way to fill it again.
- Transfer with events (`data/messaging`) or a tool for changes of the database, never with a double write of the program.
- **Doubled rows are normal** with repeated transfer. Every row has a unique identifier from the source, and evaluations are correct in spite of doubles.
- A wide table with repeated names is right here; the rules against repetition from `data/sql` apply to the source. State which value applies after a change of name: the one at the time or the present one.
- Figures that are shown have one definition in one place (view), with time zone, currency and handling of missing values. Regularly compare sums with the source.
- **Personal data:** only pseudonyms and what is needed, because deletion of single rows is expensive. The way of deletion is tried before the first real data (`security/data-protection`).
- Users and programs with free queries have an own account, only reading, with limits for time, memory and rows.

## ClickHouse

### Version and suitability

- Apache-2.0. Use a version with long support (*LTS*, published in March and August) in production; others receive corrections only for about three months.
- Good: adding many rows, sums over few columns. Bad: single rows by key at high frequency, frequent changes, transactions over several tables.

### Tables

- Engine of the `MergeTree` family; with several servers `Replicated…` with ClickHouse Keeper.
- **`ORDER BY` is the most important decision** and can hardly be changed later: columns that are used in filters, from few to many different values, then time. It also determines the compression.
- **The primary key is not unique.** `ReplacingMergeTree` removes doubles only at some later time: queries use `FINAL` or `argMax`, or tolerate doubles.
- `PARTITION BY` is for deleting old data, not for speed: usually by month, far below 1000 partitions, never by customer or user.
- Exact and small types, `LowCardinality(String)` for few different values, `Decimal` for money, `DateTime64(3, 'UTC')`. `Nullable` only if missing has a meaning.
- Period of keeping with `TTL`, best for whole partitions (`ttl_only_drop_parts = 1`).

### Writing

- **In large groups:** 10,000 to 100,000 rows, about one group per second and table. Single rows lead to "too many parts" and to a stop.
- If the program cannot collect: `async_insert = 1` **with `wait_for_async_insert = 1`.** With 0, errors and losses remain unnoticed.
- Repeat a failed group unchanged and with the same `insert_deduplication_token`, so that it is not counted twice.
- `ALTER TABLE … UPDATE` and `DELETE` rewrite whole files in the background: only rarely and collected. For changing data choose a fitting engine, or `DELETE FROM` for few rows.
- Materialized views calculate **only from newly inserted rows,** not from existing or changed ones. Fill the past separately, and use `AggregatingMergeTree` with `-State` and `-Merge`.

### Reading

- Only the needed columns, never `SELECT *`. Filter on the first columns of `ORDER BY`; check with `EXPLAIN indexes = 1`.
- Filter and reduce before a `JOIN`, with the smaller table on the right; for small lists use *dictionaries*.
- `uniq`, `quantile` are estimates: use `uniqExact`, `quantileExact` where a number must be exact, and state it.
- **An empty cell in a `LEFT JOIN` is `0` or an empty text,** not `NULL`, unless `join_use_nulls = 1`.

### Security

- Password or certificate for every account, also `default`, which is limited to local access. Ports 8123 and 9000 only internally, outside only with TLS (8443, 9440).
- Values as parameters: `{id:UInt32}`, never joined into the text.
- Accounts of the application receive no rights for `url`, `file`, `s3`, `remote`, `mysql` and similar sources: they read files and reach the internal network.
- Limits in a profile: `max_execution_time`, `max_memory_usage`, `max_rows_to_read`, `readonly`. Separate customers with row policies **and** the filter in the program.

### Observation and backup

- Number of parts per partition, delay of copies, failed changes (`system.mutations`), memory, disk, slow queries (`system.query_log` with its own `TTL`).
- `BACKUP … TO S3(…)`, restored regularly as a test. A copy on a second server is not a backup.
