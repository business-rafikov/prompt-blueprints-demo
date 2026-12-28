# API

Rules for every interface through which components of a system, or different systems, talk to each other: REST, procedural calls (RPC), GraphQL, webhooks, events, live connections, files, and calls within one computer.

| Subject | Topic |
|---|---|
| Which components exist, and when a module becomes a service | `main/architecture` |
| Order of events, behaviour on failure | `workflow/workflow` |
| Rights, limits, attacks | `security/security`, *APIs* |
| Repeated requests, processes over several systems | `data/transactions` |
| Queues and streams | `data/messaging` |

## Choice

First decide **who waits for whom**, then the technology.

| Need | Choice |
|---|---|
| Public interface, partners, browser, mobile app | **REST with JSON** |
| Calls between own services, many small calls, streams, strict types | **gRPC** or Connect; REST is sufficient for a few services |
| Own web client and server in the same repository and language | REST, or typed calls of the framework (tRPC, server functions) |
| Several clients need very different parts of connected data | **GraphQL**, if REST with a few suitable addresses is not sufficient |
| Something **has happened**, several receivers, nobody waits | **Events** (`data/messaging`) |
| Inform a foreign system | **Webhook** |
| Server informs the open page or app | **Server-Sent Events**; both directions: **WebSocket** |
| Sound, picture, play in real time | WebRTC (`business/legal`, *Media formats*) |
| Large amounts at fixed times | **Files**, copy of the data |
| Programs on the same computer | Call in the process, standard input and output, local socket |
| Tools for an AI model | MCP (*Interfaces for AI*) |
| Existing system with SOAP, OData, XML-RPC | Keep it, behind an adapter |

- **As few kinds as possible.** Usual are one for the outside, one for inside and one for events. Each further one is a decision of the user (`workflow/decisions`).
- **A call needs both sides to be available at the same time; an event does not.** If the caller does not need the answer for its next step, choose the event.
- **NEVER** use a common database, common files or common memory as a hidden interface between services.

## General rules

Apply to all kinds.

### Contract

- **MUST: the contract is a file that a program can read** (table), stands in version control and is the only source. It is agreed **before** the code. Documentation, types, clients and checks are generated from it, or a check in CI proves that code and contract match.

| Kind | Description |
|---|---|
| REST | OpenAPI 3.1 or 3.2, as far as the used tools support it |
| gRPC, Connect | `.proto` files, edition or `proto3` |
| JSON-RPC | OpenRPC |
| GraphQL | Schema (SDL) |
| Events, WebSocket | AsyncAPI 3, CloudEvents for the envelope |
| Files, single structures | JSON Schema, XSD, schema of Parquet or Avro |

- For each interface the project file states: owner, users, kind, login, limits, goal for availability and speed, version, end date if it has one.
- **Only the shape needed outside.** Tables, classes and internal names do not appear: a change inside must not change the interface.
- One vocabulary for all interfaces, the one of `business/product`. The same thing has the same name, type and format everywhere.
- Examples in the contract are correct, invented and tested.

### Data

- Time in UTC by RFC 3339; a calendar date without time; duration with its unit in the name (`timeoutSeconds`). Money as amount **and** currency, the amount as text or whole number of the smallest unit, never as a floating point number.
- Identifiers are text. Numbers above 2⁵³ too, because JavaScript rounds them.
- Lists of values may grow: receivers treat an unknown value in a defined way.
- Missing, `null` and empty are different. The contract says what each means.
- Text in UTF-8. Large contents by address, not within JSON.

### Errors

- **Stable code, clear message, identifier of the request,** and for input the field concerned. Users of the interface react to the code, never to the text.
- State whether repeating helps, and when. Distinguish: wrong input, no login, no right, not found, conflict, limit reached, our error, not reachable, **result unknown**.
- No internal details: no paths, queries, versions or stack traces.
- An error is reported as an error, never as success with an error text inside. Partial success in a batch is stated for each entry.

### Calling

- **Every call has a time limit** and passes on the remaining time. Repeating, pauses and circuit breaker: `main/architecture`, *Failure*.
- Repeat only what is safe to repeat: reading, or changes with an idempotency key (`data/transactions`, *Same request, one effect*).
- **No call per row:** fetch many identifiers with one call. Independent calls run at the same time, with a limit.
- Reuse connections, compress larger answers, transfer only necessary fields.
- Pass on `traceparent` and the identifier of the request (`deployment/monitoring`).

### Lists and long work

- **Every list has pages and a maximum size,** also if there are only ten entries today. Continue by a mark (*cursor*), not by number, where data changes or is large. Fixed order, with a unique last criterion.
- The total number only on demand, because counting can be expensive.
- **Work longer than a few seconds** is accepted and continues in the background: the answer contains an address for the state (waiting, running, finished, failed, progress), cancelling is possible, the result has an expiry.

### Change and versions

- **Inside a version only additions:** new field that is not required, new address, new optional parameter. **Breaking are:** removing, renaming, another type, another meaning, another unit, a new required field, stricter checks, another default, another order.
- Receivers ignore unknown fields in answers. For input, unknown fields are refused, so that typing errors are noticed.
- **A program compares old and new contract in CI** (for example oasdiff, Buf, a checker for GraphQL) and stops breaking changes.
- A breaking change is a **new version beside the old one**. End of the old one: announce with a date agreed with the user, mark it in contract and answers, measure who still uses it, inform them, then switch it off.
- Between own services: first extend, then change all users, then remove. Old and new version always work together, because they are never delivered at the same moment.

### Security

- **Every input is checked at the border against the contract:** type, length, range, permitted values. Internal callers are no exception.
- `security/security`, *APIs* applies to internal interfaces too: login, rights for each object **and** each field, limits.
- **Login:** people through OpenID Connect with short-lived tokens; programs through OAuth 2.0 *client credentials*, mTLS or the identity of the platform. Simple API keys only for low risk: shown once, stored as a hash, with rights, expiry and exchange without interruption. Never in an address.
- The receiver checks signature, issuer, **audience** and expiry of a token. A token for one service is not accepted by another.

### Tests

- [ ] Code and contract match (for example Schemathesis for OpenAPI and GraphQL, only against the own test system).
- [ ] Each user of an interface has contract tests that also run at the provider (for example Pact), for the present and the previous version.
- [ ] Every error of the contract is triggered once, also time limit and "result unknown".
- [ ] Second user, foreign identifier, missing right, too large input, last page, empty list.
- [ ] Same changing request twice and at the same time.

## REST

**MUST:** HTTP as in RFC 9110, errors as in RFC 9457.

- **Addresses name things, methods name actions:** `/v1/orders/123/items`. Plural, lower case, words with hyphens, at most two levels of nesting. Fields in JSON are written uniformly (`camelCase` unless the project decides otherwise).

| Method | Use | Can be repeated |
|---|---|---|
| `GET` | Read, **never changes anything** | Yes |
| `QUERY` | Read with a large or confidential question in the body (RFC 10008, June 2026). Check whether browser, proxy, protection and libraries support it; until then `POST` to `/orders/search` | Yes |
| `POST` | Create, start an action | **Only with an idempotency key** |
| `PUT` | Replace completely, or create at a known address | Yes |
| `PATCH` | Change single fields, format stated (`application/merge-patch+json`, RFC 7396) | Only if described so |
| `DELETE` | Delete | Yes |

- **An action that is not a thing** gets a thing of its own (`POST /orders/123/cancellation`) or a clear verb at the end (`POST /orders/123/cancel`). One way in the whole project.

| Status | Meaning |
|---|---|
| `200`, `201` with `Location`, `204` | Done; created; done without content |
| `202` | Accepted, continues in the background |
| `400`, `422` | Not readable; readable but wrong in content |
| `401`, `403`, `404` | Not logged in; no right; does not exist, **also if its existence shall not be revealed** |
| `409`, `412` | Conflict; changed meanwhile |
| `429`, `503` with `Retry-After` | Limit reached; temporarily not available |
| `500` | Our error, never for wrong input |

- **Simultaneous changes:** answer with `ETag`, change with `If-Match`; if it is missing where needed: `428`.
- **Cache:** every answer states `Cache-Control`; personal ones `private` or `no-store`. `ETag` saves the transfer of unchanged data.
- Filters, sorting and choice of fields by a fixed list of permitted parameters, not by free expressions.
- **Version in the address** (`/v1/`). End of a version with the headers `Deprecation` (RFC 9745) and `Sunset` (RFC 8594).
- Limits are stated in the answer; the headers `RateLimit` and `RateLimit-Policy` are still a draft: check their state.
- Nothing confidential in addresses, because they appear in logs.
- Browser from another origin: CORS with an exact list (`security/security`, *Web*).
- Upload and download of large files directly to the storage with a short-lived signed address (`data/object-storage`).
- Links to further steps (HATEOAS) only if clients really use them.

## Procedural calls (RPC)

The caller starts a named function: `CreateOrder`, `CalculatePrice`. Suitable inside a system and for actions that are not things.

**For all kinds**

- **A call over the network is not a local one:** it can be slow, fail, or succeed without the answer arriving. Generated clients hide this; the code must not.
- Complete tasks instead of many small steps. Own type for request and answer of each function, also if it has only one field, so that it can grow.
- The contract marks which functions only read and which may be repeated.

### gRPC and Connect

- **MUST:** the [guides of gRPC](https://grpc.io/docs/guides/) and the style guide of Protocol Buffers; Buf checks style and compatibility.
- **NEVER** use the number of a field again or change its type; removed ones become `reserved`. The first value of a list is `…_UNSPECIFIED = 0`. Where missing and zero differ: `optional`.
- Package with version (`shop.orders.v1`).
- **Deadline for every call,** passed on to further calls. Without it a call waits forever. The server stops its work when the caller has given up.
- Status codes by their meaning: `INVALID_ARGUMENT`, `NOT_FOUND`, `FAILED_PRECONDITION`, `ABORTED`, `RESOURCE_EXHAUSTED`, `UNAVAILABLE`. Only `UNAVAILABLE` is usually repeated. Details in the structured error of Google (`google.rpc.Status`).
- Long connections: distribute **each request** among the instances, limit the age of connections, *keepalive* agreed on both sides.
- Streams only for real streams: they are harder to distribute, repeat and watch. Limit size and duration, respect the pace of the receiver.
- Limit for the size of a message (4 MB for receiving by default): do not raise it for files.
- mTLS inside too. *Reflection* and health check: the first is off outside development, the second on.
- Browsers cannot speak gRPC directly: Connect or gRPC-Web with a proxy.

### JSON-RPC

- Version 2.0 with `id`. Without `id` there is no answer, also not for errors: only for messages that may be lost.
- Errors are in the body, usually with HTTP status 200: watch and count them there.
- Batches have a maximum number; the order of processing is not guaranteed.
- Suitable for language servers, MCP, blockchain nodes and connections in both directions. For a new general interface REST or gRPC is better.

### Typed calls of a framework

- tRPC, server functions of React and similar: only between client and server **delivered together**. Not for partners or mobile apps, whose old versions remain in use.
- **Each server function is a public address,** also without a visible button: check input, login and rights in the function itself.
- Types of the language do not check anything at runtime: validate with a schema.

## GraphQL

- **MUST:** the [current specification](https://spec.graphql.org/) (state: September 2026) and the [specification of GraphQL over HTTP](https://http-spec.graphql.org).
- The schema describes the subject, not the tables. Fields can be empty by default; "never empty" only if this is certain, because one error otherwise empties the whole answer.
- **No query per row:** collect and fetch together (*DataLoader*), one per request.
- **Protection:** limits for depth, number of fields, aliases and **calculated cost**, time limit, size. For own clients only stored queries (*persisted* or *trusted documents*). Introspection and suggestions are off in production if the interface is not public.
- Rights are checked where the data is fetched, for each object and field, not in the entry point: every path in the graph leads there.
- Lists by the *Connections* pattern with a required limit.
- Mutations: one per task with own input and result type. Expected errors are part of the result, unexpected ones in `errors`.
- No versions: add fields, mark old ones with `@deprecated`, measure use, remove.
- Watch by name of the operation, because address and status are always the same.
- Several services behind one graph (*federation*) only with several teams.

## Webhooks

**Sending**

- Save the event together with the change (*outbox*), then send it. Repeat with growing pauses for a stated time, then set aside, inform the receiver, and allow sending again.
- **Signature** over identifier, time and raw content by a known pattern (for example Standard Webhooks), with a secret for each receiver and exchange without interruption.
- Small content: type, identifier, time, version. The receiver fetches details if needed. No confidential data.
- **The address is foreign input:** HTTPS only, no internal addresses, checked at every sending, no following of redirects (`security/security`, *Input*).
- The receiver can see the list of deliveries, test and switch off.

**Receiving**

- Check **signature and time on the raw content** before reading it. Compare without revealing time differences.
- Store, answer with `2xx` within a few seconds, then process in the background, **only once** by identifier.
- Order and arrival are not guaranteed: query the present state, and compare regularly, because messages get lost.

## Events

Structure, sending, receiving and products: `data/messaging`. For the interface:

- **An event states what happened** (`order.paid`), not what others shall do. The sender does not know the receivers.
- Decide the content: only the identifier (receivers ask back), or the state needed (receivers are independent, but data is copied). State it in the contract.
- An event is a public contract like any other, with owner, version and list of receivers.
- Internal events of a service are not passed outside unchanged.

## Live connections

| Way | Suitable | Remark |
|---|---|---|
| **Asking regularly** | Few users, delay does not matter | Simplest; with `ETag` and growing pauses |
| **Server-Sent Events** | Messages from server to browser, answers of AI in parts | Ordinary HTTP, connects again by itself, continues with `Last-Event-ID` |
| **WebSocket** | Both directions, frequent: chat, common editing | Own rules for everything HTTP otherwise provides |
| WebTransport | Many independent streams, loss permitted | Check support by browsers and servers |

- **WebSocket:** login and `Origin` are checked when connecting, rights **for every message**, and the connection ends when the login does. Token not in the address. Limits for size, rate and connections for each user.
- Each message has type, identifier and version. Signs of life in both directions, connecting again with random pauses, so that not all return at once.
- **After an interruption nothing is missing:** the client names the last message it has seen, or loads the state anew.
- With several instances, messages are distributed through a common system (`data/messaging`, `data/key-value`). The slowest receiver must not fill the memory: limit the queue, then disconnect.
- The live connection is a faster way, not the only one: the state can also be queried.

## Files and batches

- For large amounts, partners without an interface, and evaluation. Formats: `data/files`.
- Name with sender, content, period and running number. Write under a temporary name, then rename, so that no half file is read. Checksum, number of records and totals in an accompanying file.
- A file can be delivered twice, too late or not at all: processing can be repeated, and absence causes an alarm.
- Encrypted way (SFTP with keys, object storage with short-lived rights), encrypted content for confidential data, no permanent keeping at the place of transfer.
- For each file a report: accepted, refused with line and reason.

## Within one computer

| Way | Rules |
|---|---|
| **Call in the process** between modules | `main/architecture`, *Stage 1: isolated modules* |
| **Command line** | Result to the standard output, messages to the error output, exit code not 0 on failure, `--json` for programs. Arguments as a list, never as one text. No secrets in arguments, because others can see them |
| **Local socket, named pipe** | Rights by owner and folder, check who is connecting. Preferred over a port on `localhost`, which every program and even web pages can reach |
| **Common memory** | Only for very large amounts after measuring; fixed layout with version, clear owner, protection against simultaneous access |
| **Libraries in another language** (FFI) | One thin layer; who frees the memory is written down; no exceptions across the border |
| **Plugins** | Small interface with version. Foreign code in a separate process or WebAssembly with granted rights only |
| **Between apps** (intents, deep links, `postMessage`) | Input like from the internet: check sender or origin and content; send only to an exact target |

## Interfaces for AI

- **Tools for a model** (function calls, MCP) and **between agents** (A2A): security, rights and approval in `main/ai`, *Agents and tools* and *Security*.
- A tool is a small view of an existing interface with the rights of the user, not a second way around the rules.
- Few tools with clear names, exact input schema, short answers, and errors from which the model can continue. Descriptions are part of the contract and are tested.
- These standards change quickly: write down the version, and keep the adapter thin. MCP, for example, has had no sessions and no opening handshake since version 2026-07-28: state that several calls need is passed as an ordinary argument, and its rights are checked at every call.

## Existing protocols

- **SOAP, XML-RPC, OData, CORBA and others** are not chosen for something new, unless the partner demands it. They stay behind one adapter that translates into own types.
- SOAP: generate the client from the WSDL, XML without external entities (`data/files`), check signatures with a ready library, keep WSDL and XSD in the repository.
- OData: permitted options as a list, limits as with GraphQL.

## Several components together

- **One entry from outside** (*gateway*): TLS, login, limits, distribution, logs. It contains no business rules. Services still check rights themselves.
- **Own entry for each kind of client** (*backend for frontend*) if web, app and partners need very different answers. It gathers and shortens, and decides nothing.
- **Answers put together from several services:** at the same time, with a common time limit, and a stated result if one part is missing. If this is needed often, keep a copy for reading that is filled by events.
- At most two calls in a row wait for each other (`main/architecture`, *Rules for services*).
- A picture or table in the project file shows **every connection:** from, to, kind, content, login, behaviour on failure. A connection that is not listed is closed in the network (`environment/infrastructure`, *Network*).

### Using foreign interfaces

- One adapter with own types and own errors (`main/architecture`, *Structure*). The names of the provider do not spread through the code.
- Use the official library if it is maintained, with a fixed version of the interface. Read limits, prices, terms and announcements of changes.
- **Answers are untrusted:** check the structure, size and values. Unknown fields are ignored, missing required ones are an error, not a guess.
- Respect limits by an own brake **before** the provider refuses, and obey `Retry-After`.
- Tests use recorded, cleaned answers; a regular check against the test system of the provider notices changes.
- State what happens if the provider fails, changes prices or ends the service.
