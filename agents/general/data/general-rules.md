# General rules

Apply to every kind of storage. Every other file in this area, also in `agents/current/data/` where it fits, has the same order: first the section *General rules*, then one section for each system, format or region. Read the general one and those that the project uses. A project with several databases uses one project file per database, for example `sql-billing.md` in `agents/current/data/`, which belongs to `data/sql`.

## Structure

- One database is the main one. Add another kind of storage only for a measured or evident need; say which one holds the truth and how the other is rebuilt from it.
- **The project file describes the complete schema:** every table or collection with its purpose, and every field with type, whether it may be empty, meaning and allowed values. Update it in the same task as the schema.
- Schema may be described as in text as in graphic diagram in SVG format. The text is the complete source, the diagram an overview.
- **Each part of the system owns its data.** Other parts use its interface and never read or change its tables directly, also inside one application. This makes it possible to separate parts later.
- Values are stored independently of language: ISO 8601 dates, ISO 4217 currencies, ISO 3166 countries, BCP 47 languages, stable keys instead of translated labels.

## Identifiers

- Identifiers visible outside cannot be guessed or counted: UUID or a separate random identifier. This does not replace the check of rights.
- Data about a customer can be found through one internal identifier everywhere, including logs, files, caches and copies, so that it can be exported and deleted.

## Life of the data

- For each kind of data, state its lifecycle: who creates it, how long it is kept, what deletes it, whether it is in the backup. Personal data: `security/privacy`, `data/data-protection`.
- Data that grows without limit (events, logs, history) has a plan from the start: division by time, summary, archive, deletion.
- Deleted by mistake: important records are first marked, with a way to restore them and a date for the real deletion. Data that must be deleted by law is an exception.

## Protection

- **NEVER** delete, overwrite or change production data without the user's approval for exactly this action and a verified backup.
- Backups: `environment/infrastructure`, *Backups*.
