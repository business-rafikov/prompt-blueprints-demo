# SQL

Style of queries. **MUST:** follow the documentation of the exact database and version. Schemas, indexes and migrations: `data/sql`. Simultaneous changes: `data/transactions`.

- Keywords in upper case, names in `snake_case`, one clause per line in longer queries.
- Values only as parameters. Names of tables and columns that must be variable come from an allowed list.
- List the needed columns; no `SELECT *` in application code.
- Every list has `ORDER BY` with an unambiguous order and a `LIMIT`. For long lists, continue after the last key instead of `OFFSET`.
- `UPDATE` and `DELETE` always have a `WHERE`; if all rows are meant, a comment says so.
- No queries inside loops: join, or load the records in one query.
- Consider `NULL` explicitly in comparisons, `NOT IN` and aggregates.
- Check the execution plan of new queries on large tables with realistic amounts of data.
