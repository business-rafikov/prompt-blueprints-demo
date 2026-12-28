# Vector

Storage and search of vectors (*embeddings*): search by meaning, recommendations, similar pictures. How the product uses the results with an AI model: `main/ai`.

## General rules

### Choice

1. **Up to some million vectors, and PostgreSQL is already used:** pgvector. Rights, transactions, backups and deletion stay in one place.
2. **A search engine is already used:** its vector fields (`data/search`), above all for combined search.
3. **Own vector database** only if a measurement with real amounts shows that the first two are not sufficient.

For a few thousand vectors, an exact comparison without an index is fast enough and always correct.

### Data

- **The vector is derived data.** The original text or picture stays in the main database, and all vectors can be calculated again.
- Beside each vector: identifier of the source, position of the part, name **and version of the model**, number of dimensions, hash of the content, language, and the fields needed for rights and filters.
- **NEVER** compare vectors of different models or versions. Changing the model means: fill a second column or collection, compare the quality, switch, delete the old one.
- Use the distance function the model was made for (usually cosine; for normalized vectors the inner product gives the same order and is faster). Index and query use the same one.
- Changed sources are found by the hash and calculated again; deleted ones disappear from the index at once (`security/data-protection`: embeddings of personal texts are personal data).

### Search

- **Rights are part of the query, not a filter afterwards.** Otherwise foreign content is found, or too few results remain. Separate customers by partition, collection or a mandatory filter added by the server.
- Approximate indexes (HNSW, IVF) do not find everything. **Measure the share of correct results** (*recall*) against the exact search with real queries; state the goal in the project file, for example 95 % of the first 10.
- Filters and approximate indexes together can return too few results: test with rare filters.
- **Combined search** (words and vectors, joined for example with *reciprocal rank fusion*) is usually better than vectors alone, because names, numbers and codes are found only by words.
- Set a lower limit for similarity from a measurement. "Nothing found" is a permitted answer.
- Plan memory: number × dimensions × 4 bytes, plus the index. Halved precision (2 bytes) usually costs little quality: measure.

## PostgreSQL with pgvector

- Licence of PostgreSQL, permitted. State in December 2026: version 1.0. Read its upgrade notes, because it changed defaults: repeated index scans for HNSW are on.
- `HNSW` as the usual index; `IVFFlat` only after the table is filled, because it calculates its groups from existing data.
- Limits for an index: `vector` 2000 dimensions, `halfvec` 4000. For more, shorten the vectors if the model permits it.
- An index is used only with `ORDER BY <distance> LIMIT n` and the operator that fits its class (`<=>` with `vector_cosine_ops`). Check with `EXPLAIN`.
- Few different filter values: partial index; many, or one per customer: partitions. `NULL` and, for cosine, zero vectors are not in the index.
- Create the index `CONCURRENTLY`, with enough `maintenance_work_mem`.

## Qdrant, Milvus

- Both Apache-2.0. Qdrant is simpler to run; Milvus is for very large amounts and needs several components.
- **Login is off by default:** set keys, TLS and an internal network before the first data.
- Create indexes for the fields used in filters **before** loading (Qdrant: *payload index*).
- One collection with a field for the customer instead of one collection per customer.
- Backup with snapshots, although everything can be calculated again: time and cost of a new calculation are stated.

## Others

- Valkey: module `valkey-search` (`data/key-value`), for short-lived data in memory.
- Elasticsearch, OpenSearch, Solr, Lucene: `data/search`. ClickHouse: `data/analytical`, for analyses with exact comparison.
