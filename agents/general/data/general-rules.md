# General rules

Apply to every kind of storage. A project with several databases uses one project file per database, for example `sql-billing.md` in `agents/current-project/data/`, which belongs to `data/sql`.

- One database is the main one. Add another kind of storage only for a measured or evident need; say which one holds the truth and how the other is rebuilt from it.
- **The project file describes the complete schema:** every table or collection with its purpose, and every field with type, whether it may be empty, meaning and allowed values. Update it in the same task as the schema.
- Schema may be described as in text as in graphic diagram in SVG format. The text is the complete source, the diagram an overview.
- For each kind of data, state its lifecycle: who creates it, how long it is kept, what deletes it, whether it is in the backup. Personal data: `main/privacy`.
- **NEVER** delete, overwrite or change production data without the user's approval for exactly this action and a verified backup.
- A backup counts only when restoring it was tried.
- **Each part of the system owns its data.** Other parts use its interface and never read or change its tables directly, also inside one application. This makes it possible to separate parts later.
- Identifiers visible outside cannot be guessed or counted: UUID or a separate random identifier. This does not replace the check of rights.
- Data about a customer can be found through one internal identifier everywhere, including logs, files, caches and copies, so that it can be exported and deleted.
- Data that grows without limit (events, logs, history) has a plan from the start: division by time, summary, archive, deletion.
- Deleted by mistake: important records are first marked, with a way to restore them and a date for the real deletion. Data that must be deleted by law is an exception.
- Values are stored independently of language: ISO 8601 dates, ISO 4217 currencies, ISO 3166 countries, BCP 47 languages, stable keys instead of translated labels.
