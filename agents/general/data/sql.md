# SQL

## General rules

- The database protects its own consistency: primary and foreign keys, `NOT NULL`, `UNIQUE`, `CHECK`. Do not rely on application code alone.
- Normalize first. A stored copy or derived value needs a reason and a described way to keep it correct.
- Index columns used for filtering, joining and sorting. Every index costs writing time; do not add them on suspicion.
- Changes that belong together are in one transaction. Transactions are short and contain no network calls.
- Simultaneous changes, locks, repetition: `data/transactions`.
- The application's account cannot change the schema; migrations use a separate one. Read-only parts use a read-only account. Queries written by an AI model: `main/ai`, *Database queries by the model*.
- Query style: `coding/sql`.
- Reports and analyses do not load the main database: read-only copy, prepared views, or a database for analysis (for example ClickHouse). State how old the data may be.
- A read-only copy lags behind: what a user has just saved is read from the main database.
- Slow queries are recorded and examined regularly.

### Migrations

- Every change of the schema is a migration in the repository. **NEVER** change a schema by hand, or edit a migration that was already released.
- Test it on an empty database and on one with realistic existing data.
- Change in steps that work with the old and the new version of the application: add, copy, switch over, and remove only in a later release.
- On large tables avoid long locks and copy data in portions.
- Every migration states whether it can be undone. If not, the way back is described (`main/maintenance`, *Large changes and migrations*).

## PostgreSQL

- `timestamptz` for points in time, `numeric` for money, `text` instead of `varchar(n)` unless the limit is a rule, identity columns instead of `serial`.
- `jsonb` only for data with a truly variable structure, not to avoid designing a schema.
- Create and drop indexes on large live tables with `CONCURRENTLY`, outside a transaction. Set `lock_timeout` for migrations.
- Foreign keys do not create an index on the referring column; add it where needed.
- Limit the number of connections, with a pool if necessary.

## MySQL/MariaDB

- InnoDB, `utf8mb4` with a deliberately chosen collation, strict SQL mode.
- `DECIMAL` for money. `DATETIME` in UTC; `TIMESTAMP` has a limited range.
- Schema changes commit implicitly and cannot be rolled back: one change per migration.
- MySQL and MariaDB differ (JSON, vectors, sequences, optimizer). Name the exact product and version and check its own documentation.
