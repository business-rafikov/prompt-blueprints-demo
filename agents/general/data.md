Rules for stored data. *General rules* apply to every kind of storage. Each other section corresponds to a file in `agents/current-project/data/`: `data/sql`, `data/nosql`, `data/key-value`, `data/files`. A project with several databases uses one file per database, for example `data/sql-billing.md`.

# General rules

- One database is the main one. Add another kind of storage only for a measured or evident need; say which one holds the truth and how the other is rebuilt from it.
- **The project file describes the complete schema:** every table or collection with its purpose, and every field with type, whether it may be empty, meaning and allowed values. Update it in the same task as the schema.
- Schema may be described as in text as in graphic diagram in SVG format. The text is the complete source, the diagram an overview.
- For each kind of data, state its lifecycle: who creates it, how long it is kept, what deletes it, whether it is in the backup. Personal data: `main/privacy`.
- **NEVER** delete, overwrite or change production data without the user's approval for exactly this action and a verified backup.
- A backup counts only when restoring it was tried.
- Values are stored independently of language: ISO 8601 dates, ISO 4217 currencies, ISO 3166 countries, BCP 47 languages, stable keys instead of translated labels.

# SQL

- The database protects its own consistency: primary and foreign keys, `NOT NULL`, `UNIQUE`, `CHECK`. Do not rely on application code alone.
- Normalize first. A stored copy or derived value needs a reason and a described way to keep it correct.
- Index columns used for filtering, joining and sorting. Every index costs writing time; do not add them on suspicion.
- Changes that belong together are in one transaction. Transactions are short and contain no network calls.
- The application's account cannot change the schema; migrations use a separate one. Read-only parts use a read-only account.
- Query style: `coding/sql`.

## Migrations
- Every change of the schema is a migration in the repository. **NEVER** change a schema by hand, or edit a migration that was already released.
- Test it on an empty database and on one with realistic existing data.
- Change in steps that work with the old and the new version of the application: add, copy, switch over, and remove only in a later release.
- On large tables avoid long locks and copy data in portions.

## MySQL/MariaDB
- InnoDB, `utf8mb4` with a deliberately chosen collation, strict SQL mode.
- `DECIMAL` for money. `DATETIME` in UTC; `TIMESTAMP` has a limited range.
- Schema changes commit implicitly and cannot be rolled back: one change per migration.
- MySQL and MariaDB differ (JSON, vectors, sequences, optimizer). Name the exact product and version and check its own documentation.

## PostgreSQL
- `timestamptz` for points in time, `numeric` for money, `text` instead of `varchar(n)` unless the limit is a rule, identity columns instead of `serial`.
- `jsonb` only for data with a truly variable structure, not to avoid designing a schema.
- Create and drop indexes on large live tables with `CONCURRENTLY`, outside a transaction. Set `lock_timeout` for migrations.
- Foreign keys do not create an index on the referring column; add it where needed.
- Limit the number of connections, with a pool if necessary.

# NoSQL

- Use it when the data or the access pattern needs it, not to avoid a schema. The structure is documented as strictly as SQL tables.
- Design for the known queries, and list them in the project file.
- Documents carry a version of their structure; code reads old versions, or a migration converts them.
- Describe where data may be temporarily inconsistent and what the user sees then.

## MongoDB
- Validate collections with a JSON Schema.
- Embed what is read together and stays small; reference what grows without limit or is shared.
- `Decimal128` for money. Write concern `majority` for important data.
- Never pass foreign objects into a query unchecked, because they can contain operators such as `$ne`.

# Key-Value

- For caches, sessions, locks, counters and queues. State for each whether losing it is acceptable.
- Every key follows a documented pattern, for example `app:area:id`. Every cache entry has an expiry time.
- Say what makes a cache entry invalid. The system must work, perhaps more slowly, with an empty cache.
- Never share a cached personal response between users.

## Redis
- Set `maxmemory` and an eviction policy that fits the use. Do not mix cache and data that must survive in one instance.
- `SCAN` instead of `KEYS`. Several connected steps in a transaction or a script.
- Locks have an expiry time and an owner, and only the owner releases them.
- Never reachable from the internet; login and limited rights are on.
- Check the licence of the chosen version (`legal/licenses`); Redis changed it several times, and Valkey is a compatible alternative.

# Files

- Read with an established library, not with own text patterns. Foreign files: `main/security`, *Input*.
- Large files are processed as a stream. Written files appear under their final name only when they are complete.
- An export states its format and version. An import checks everything first and reports errors with their position, without leaving half of the data.
- Repeating an import does not create duplicates.
- Large or generated files are not committed unless the project file permits it.

## Office documents
- DOCX, XLSX and similar formats are ZIP archives with XML: the limits for unpacking and the rules for XML apply. Never execute macros.
- Spreadsheets change data: write identifiers, leading zeros and long numbers as text, and dates as real dates.
- PDF is a format for display. Extracted text can have a wrong order, and scans need OCR; mark uncertain values.

## CSV
- UTF-8, RFC 4180 quoting, a header row. State the delimiter, and whether there is a byte order mark (Excel may need one).
- Numbers and dates in exports for machines do not depend on the language.
- Protect cells against formula injection when people may open the file in a spreadsheet.

## JSON
- Validate foreign JSON against a schema. Unknown fields are ignored or refused, but this is decided deliberately.
- Money and numbers over 2^53 as text. Points in time in ISO 8601 with time zone.
- One naming style for keys in the whole project. For many records, one object per line (JSON Lines).

## XML
- Switch off external entities and DTDs. Limit size and depth.
- Take namespaces into account, and validate against the XSD where an official one exists.

## Graphic files
- Keep the original or say that it is lost. State formats, maximum dimensions and quality.
- Remove metadata such as the place of the photo before storing or publishing. Apply the EXIF rotation first.
- Limit the number of pixels before decoding, not only the file size.
- SVG can contain scripts: sanitize foreign SVG or refuse it.
