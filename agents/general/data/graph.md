# Graph

Data in which the **connections** are the main thing: networks of people, companies, roads, cables or devices, dependencies, rights, recommendations, knowledge graphs.

## General rules

### Choice

- **First the existing SQL database:** a table of nodes and a table of edges, with recursive queries. This is sufficient for trees, dependencies and searches over a few steps.
- An own graph database only if queries over **many steps with changing patterns** are the core of the product, and a trial with real data was clearly better.
- For calculations over the whole graph (importance, groups, shortest paths for all), a library on an exported copy is often enough (NetworkX, igraph; check the licence, igraph is GPL).

### Model

- Nodes are things, edges are relations with a verb and a direction (`Person -WORKS_AT-> Company`). A relation with a life of its own (contract, booking) is a node.
- The project file lists all kinds of nodes and edges, permitted combinations, properties with types, and how many edges are usual and the highest possible.
- Every node has an own stable identifier with a unique index. Internal numbers of the database are not used outside.
- State for each kind of edge: may it exist twice, may it form a circle, does it have a beginning and end in time? The database checks it, or else the code in one place.
- **Nodes with very many edges** (a country, a popular tag) slow down everything: divide them, limit the query, or store the value as a property.

### Topology of networks

For networks of pipes, cables, roads or devices, the graph describes what is connected, independent of the place. Position and shape: `data/spatial`, *Topology*.

- Connection points (ports, valves, crossings) are nodes of their own, so that a cable is connected to a certain port and not only to a device.
- Planned, built and removed states are distinguished, with a time from and to.
- Regular checks: loose ends, connections to removed parts, unintended circles, separated islands, capacity exceeded.
- A change of several parts is one transaction; there is no visible half-changed network.
- What is calculated from it (path, failure of a part) states the version of the network.

### Queries

- **MUST:** every search along edges has a highest number of steps, a `LIMIT` and a time limit. Without them, a small input can visit the whole graph.
- The starting point is found by an index. Values are parameters, never joined into the text (injection exists in Cypher and Gremlin too). Kinds of nodes and edges from outside come only from a permitted list.
- Remember visited nodes, so that circles do not lead to an endless loop.
- **Rights along a path:** a permitted end does not make the steps between permitted. Check every node and edge that is shown.
- Names in a graph of people are personal data, and connections are even more so (`security/data-protection`).

## PostgreSQL

- Recursive queries: `WITH RECURSIVE` with `CYCLE` and a counter for steps. Index on both directions of the edges. `ltree` for trees.
- **No property graphs in version 19:** `CREATE PROPERTY GRAPH` and `GRAPH_TABLE` (SQL/PGQ) were in its test versions and were removed before the release. Many articles still describe them: do not use them, and check the release notes of later versions.
- Apache AGE (Apache-2.0) adds openCypher. It supports new versions of PostgreSQL late: check before an update.

## Neo4j

- **Licence:** the Community Edition is GPLv3, runs on a single server, and lacks fine-grained rights and backup during operation; Enterprise needs a contract. Ask the user (`business/legal`, *Web projects*). Licence of the driver: Apache-2.0.
- Query language Cypher, increasingly according to the standard GQL (ISO/IEC 39075). State the version of Cypher used.
- `MERGE` only together with a uniqueness constraint, otherwise simultaneous requests create doubles. Match the nodes first, then `MERGE` only the edge.
- `PROFILE` for every important query: no `AllNodesScan`, no `CartesianProduct` by mistake.
- Large changes in portions (`CALL { … } IN TRANSACTIONS`).
- Switch off or limit `LOAD CSV` from foreign addresses and procedures such as APOC to the needed ones: they can read files and reach the internal network.

## Others

| Product | Licence | Note |
|---|---|---|
| **ArcadeDB**, JanusGraph, HugeGraph | Apache-2.0 | Permitted; check maintenance and size of the community |
| Memgraph, ArangoDB | Business Source Licence | Forbidden (`business/legal`, *Licenses*) |
| Kùzu | MIT | Archived since October 2025: not for new projects |
| RDF stores with SPARQL (Apache Jena, others) | Apache-2.0 for Jena | For linked open data and ontologies; use existing vocabularies |
