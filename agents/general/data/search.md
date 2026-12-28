# Search

Search engines with an inverted index for words. Processing of the languages themselves: `features/nlp`. Search by meaning: `data/vector`.

## General rules

### Choice

1. **The full-text search of the existing database** (PostgreSQL, MySQL) for one or two languages and simple ranking.
2. **A search engine** for many languages, facets, typing errors, suggestions, or amounts at which the database becomes slow.
3. **Lucene as a library** only inside a program on the JVM without a need for several servers.

New projects take **OpenSearch** or **Solr** (both Apache-2.0), unless a function of Elasticsearch is needed and its licence was approved.

### Index

- **The index is derived data,** never the only place. It can be built again completely from the main database at any time; the duration is known and tried.
- **Fields are defined, not guessed.** Automatic recognition of new fields is off or strict, because the first value determines the type and foreign keys create thousands of fields.
- Per field: full text (analysed), exact value (filter, sorting, facets), or both. Numbers used as identifiers are exact values.
- The same analysis when indexing and searching, except for synonyms and beginnings of words, where the difference is intended. A change of the analysis needs a new index.
- **The program uses an alias,** never the name of the index: build the new one beside, compare number and test searches, switch the alias, delete the old one later.

### Keeping it current

- Changes come through an event written in the same transaction (*outbox*, `data/transactions`), not by writing to both one after the other.
- Each document carries the version of its source; an older version never replaces a newer one. Deletion is transferred too.
- A new document is visible only after a short delay (about one second). Do not force visibility on every write; after an own change, show the data from the main database.
- Write in groups and **check the result of every single entry**: the group can be "successful" with errors inside.
- A daily comparison of number and versions finds gaps.

### Searching

- **Text of the user is never part of the query language.** Use the simple kinds of queries for it, and build the rest from objects. No scripts, regular expressions or leading `*` from outside.
- **Rights are a filter added by the server** in every query, also for suggestions, counts and facets, which otherwise reveal hidden contents.
- Exact conditions belong in the filter (without ranking, can be cached), only words into the ranking.
- Limits: time, number of results, depth. Deep pages with a mark of the last result, not with a large offset.
- Return only the needed fields. Text with highlighted matches is escaped before showing it.
- Quality is measured with a list of real searches and expected results (`main/qa`), and every change of the ranking is compared with it. Searches without a result are evaluated, without personal data.

### Operation and security

- **NEVER** reachable from the internet or directly from the browser. Login, TLS and roles are on, also internally: open search servers are among the most frequent causes of published data.
- The application has a role for its own indexes only, separate for reading and writing.
- At least three nodes for high availability, one copy per part. Few large parts (about 10 to 50 GB) rather than many small ones.
- Memory for the JVM at most half of the memory and below about 31 GB; the rest is for the file cache. Alarm before the disk is 80 % full, because writing is then stopped.
- Backups with the function of the product (*snapshot*), never by copying the files of a running server.
- Upgrade one major version at a time; an index usually can be read only by the next one.

## Elasticsearch

- **Licence:** AGPL-3.0, SSPL or Elastic License 2.0 by choice; parts only under the last one. Ask the user (`business/legal`, *Licenses*), and record the chosen one and which paid functions are used. The clients are Apache-2.0.
- State in December 2026: version 9 is current, maintenance for 8 ends in January 2027, 7 receives no corrections.
- Security is on by default since version 8: never switch it off, not even "for development" with real data.
- `dynamic: strict`; `match`, `multi_match` or `simple_query_string` for input of users, not `query_string`. Deep pages with `search_after` and a *point in time*, not `scroll` or `from` over 10,000.
- `_bulk` returns `errors: true` for single failures. Conflicts are prevented with `version_type=external` or `if_seq_no`.
- Logs and events: *data streams* with rules for their life. Keys of the application (*API keys*) with limited rights and an expiry.

## OpenSearch

- Fork of Elasticsearch 7.10 under Apache-2.0, now with its own development: similar interface, **but not the same.** Use its own clients and documentation; do not transfer examples for Elasticsearch 8 and 9 without checking.
- Security is a plugin with its own roles, including rights for documents and fields. The demo certificates and demo passwords are **never** used outside a local test.

## Solr

- Apache-2.0. State in December 2026: version 10; it needs Java 21.
- **`security.json` with login and rules is not active by default:** set it before the first data, `blockUnknown: true`, and allow only known addresses.
- **NEVER** pass parameters of the request through to Solr: `qt`, `stream.url`, `shards`, `fq` and local parameters `{!…}` change the query or reach other servers. Build the request on the server, input as a separate parameter (`q={!edismax v=$user}`).
- Own schema instead of the "schemaless" mode. Configuration belongs to version control as a configset.
- Several servers: SolrCloud with an own ZooKeeper group, protected too. Deep pages with `cursorMark`.
- `commit` is not called by the program for every change: `autoCommit` and `autoSoftCommit` are configured. Atomic changes need stored fields.
- Existing versions: read the notes for every version in between, and switch off modules that are not used.

## Lucene

- Apache-2.0, a **library**, not a server: rights, copies, network and backups are the task of the own program. Usually a server built on it is the better choice.
- One `IndexWriter` per index for the whole running time, shared by all threads; `SearcherManager` for reading. Each acquired searcher is released again.
- `commit()` makes data safe, `refresh` only visible. The index is on a local disk, not on a network drive.
- `QueryParser` with foreign text only after `QueryParser.escape`, better build queries from objects. Limit the number of parts of a query.
- An index can be read only by the next major version: build it again when upgrading.
