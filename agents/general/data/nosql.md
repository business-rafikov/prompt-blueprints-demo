# NoSQL

## General rules

- Use it when the data or the access pattern needs it, not to avoid a schema. The structure is documented as strictly as SQL tables.
- Design for the known queries, and list them in the project file.
- Documents carry a version of their structure; code reads old versions, or a migration converts them.
- Describe where data may be temporarily inconsistent and what the user sees then.

## MongoDB

- Validate collections with a JSON Schema.
- Embed what is read together and stays small; reference what grows without limit or is shared.
- `Decimal128` for money. Write concern `majority` for important data.
- Never pass foreign objects into a query unchecked, because they can contain operators such as `$ne`.
