# Architecture

Describes the components, what each is responsible for, how they depend on each other and the technology used. Text may be accompanied by diagrams in SVG format.

## Structure

- Choose the simplest structure that meets the known requirements. Several services, a queue, a cache or a plugin system need a reason that exists today.
- Each component has one responsibility and a defined interface. Dependencies go in one direction, without cycles.
- Business rules do not depend on the framework, the database, the UI or an external service. These are connected at the edges, so that they can be replaced and tested.
- An external service is called through one adapter of our own, never directly from many places.
- Rules that protect data or money are enforced on the side the user cannot change (server, database), never only in the client.

## Growth

- **Start as one application with isolated modules** and divide it only for a reason: *From modules to microservices*.
- The application keeps no state between requests, so that several copies can run.
- Prefer one database that can do several things (for example PostgreSQL with extensions) to many special ones.

## From modules to microservices

The architecture grows in stages. Each one is a complete, usable system, and **stopping at any of them is a good result**. Most products never need the last one.

| Stage | Program | Data | Communication |
|---|---|---|---|
| **1. Isolated modules** | One application, one instance or several | One database, own tables or schema per module | Call of an interface inside the process |
| **2. Ready to separate** | The same | Own schema **and own database account** per module | The same interface through a proxy; events through an outbox |
| **3. First services** | Application plus one to three services | Separated services have their own database | The proxy calls over the network; events through a message system |
| **4. Microservices** | Only services, each with several instances | One database per service | Only the network |

**MUST:** the project file states the present stage and that of each module. Changing the stage is a decision of the user (`decisions`) with a plan (`dev/planning`). No stage is skipped.

### Stage 1: isolated modules

The rules that make later separation cheap. They cost little, also if it never happens.

- **A module is a business area** (orders, customers, billing), not a technical layer (controllers, models).
- One folder per module. Visible outside is only its **interface**: functions, data types for input and output, and events. Everything else is private. **A program checks this in CI** (for example Deptrac, ArchUnit, Spring Modulith, import-linter, dependency-cruiser, `internal` in Go).
- **Own tables:** recognizable by schema or prefix. **NEVER** read, change or join tables of another module, and no foreign key across the border. The other module is referred to by identifier.
- **The interface behaves as if it were a network already:**
  - it passes simple data that can be written as JSON, never objects of the database layer, open connections, transactions or functions;
  - it offers complete tasks (`placeOrder`), not many small steps, and lists for many identifiers at once, so that no call is needed per row;
  - its errors are a fixed list, including "not reachable" and "too late";
  - changing calls carry a key against repetition (`data/transactions`).
- **No transaction over two modules.** One module saves its own data and an event in the same transaction; the others follow (*outbox* and *saga*: `data/transactions`). An exception is recorded, because it must be removed before separating.
- No cycle between modules. If two modules constantly need each other, the border is wrong: join them or cut differently. Changing borders is cheap now and expensive later.
- Shared code is only technical (logging, formats). Shared business code is a hidden dependency.

### Stage 2: proxies

- The caller knows only the interface. **Which implementation stands behind it is decided at one place by configuration:**

```text
Orders ──► interface Billing ──► local:  calls the module in the same process
                             └─► remote: calls the service over the network
```

- The remote proxy contains everything the network needs, and the caller sees nothing of it: address, login, time limit, repetition, circuit breaker (*Failure*), conversion, tracing.
- **The same contract tests** run against both implementations. The contract is written in a machine-readable form (*Public interfaces*).
- A test mode lets the local proxy convert all data to JSON and back, add delay, and sometimes fail. It finds hidden dependencies before the separation.
- The database account of each module reaches only its own schema. This proves the isolation.
- Reports that need data of several modules read a copy that is filled by events or exports, not the foreign tables.

### When to separate a module

At least one reason exists **now** and is measured or evident: very different load, another need for availability, other technology, isolation for security or law, or a separate team that is slowed down by common releases. **Not a reason:** size of the code, fashion, or "later perhaps".

Required beforehand: stage 2 reached for this module, automatic delivery (`deployment/ci-cd`), central logs and tracing (`deployment/monitoring`), and someone who operates several services. Otherwise first remove the obstacle.

Start with a module at the edge that has few callers. The heart of the business comes last or stays.

### Separating one module

One module at a time, and each step can be undone:

1. Measure the present state: load, response time, errors, calls between the modules.
2. Start the module as a service from the same code, with the contract unchanged. No new functions during the move.
3. Move the data: copy, keep in step by events or replication, compare automatically (`main/maintenance`, *Large changes and migrations*). **At every moment exactly one place is written to.**
4. Switch the proxy to remote for reading: first compare both answers without using the new one, then for a small share of users, then for all.
5. Switch writing. The way back stays ready and tested for an agreed time.
6. Remove the local implementation, old tables, the account and the switch. **A half-finished separation is worse than either state.**

After this, compare with the measurement. If the aim was not reached, clarify why before the next module.

### Rules for services

- **Only the network connects services:** no common database, no common files, no common memory. Common libraries contain only technology and may have different versions in each service.
- **Any number of instances of each service:** no state in memory or on the local disk that another request needs. Sessions, files, locks and counters are outside (`data/key-value`, `data/object-storage`).
  - Scheduled work runs once, not once per instance: by the scheduler of the platform or a lock with expiry.
  - Messages are shared among instances and can arrive twice or in another order (`data/messaging`).
  - A local cache may be outdated for a stated time, different on each instance.
  - Number of instances × size of the connection pool stays below the limit of the database.
  - Starting and stopping at any time: ready only after the start is complete; on stopping accept nothing new, finish the work, then end (`deployment/kubernetes`).
- **Finding and distributing:** calls go to a name, and the platform distributes them among healthy instances. No addresses in code. With long connections (gRPC, HTTP/2) distribute each request, not only the connection.
- **Call or event:** a call if the answer is needed at once, otherwise an event. At most two calls in a row wait for each other. Ten services in a row with 99.9 % each reach only 99 %.
- The whole time limit is passed on: a service does not work longer than the caller waits. Repeating happens at one level only, otherwise few failures become a flood.
- **A failed service reduces the function, not the whole product:** for each call it is written what the user sees then (`main/workflow`).
- **Contracts:** released services change at different times. Every version works with the previous one of its neighbours: first extend, then switch, then remove. Contract tests run in CI of both sides.
- **Security:** the internal network is not trusted. Every service proves its identity (mTLS or short-lived tokens), checks rights itself, and passes on the identity of the user, not only its own. Users reach only the gateway (`main/security`, `main/infrastructure`).
- **Each service is delivered alone,** with its own pipeline, version and responsible person. If several must be released together, they are one service in reality.
- One identifier per request through all calls, events and logs. Alarms on error rate, response time and backlog for each service.
- The whole can still be started on one computer, or single services with imitations of the others that pass the contract tests (`dev/local-deployment`).

### Signs of a wrong division

- A small change touches several services, or they must be released in a fixed order.
- Services read the same tables, or one passes on almost all calls to another.
- One click of a user causes dozens of internal calls.
- More services than people who look after them.

**Then join them again.** This is a normal correction and not a failure. With the proxies of stage 2 it is only a change of configuration and data.

## Technology

- Only the latest stable versions: `main/build-logic`, *Versions*.
- Ready solutions before own code, and no deprecated features: `coding/generated-code`.
- **NEVER** implement own cryptography, password storage or session handling (`main/security`).

## Public interfaces (API, events, file formats)

- Describe them in a machine-readable form where one exists (OpenAPI, JSON Schema, Protocol Buffers).
- A released interface stays compatible: add, do not rename or remove. A breaking change gets a new version and a transition period agreed with the user.
- Validate every input at the boundary. Errors have a stable code, a clear message and the right status, without internal details; for HTTP in the format of RFC 9457.
- HTTP methods and status codes as in RFC 9110: `GET` changes nothing, `PUT` and `DELETE` can be repeated. REST with JSON is the usual choice; gRPC between services or GraphQL needs a reason. Version in the address (`/v1/`).
- Lists are always paged and have a maximum size.
- Repeated requests: `data/transactions`, *Same request, one effect*.

## Failure

- Every call over a network has a timeout. Retry only what is safe to repeat, a limited number of times, with growing pauses.
- After repeated failures, a foreign service is not called for some time (*circuit breaker*). Its slowness must not use up all connections (separate limits).
- Decide for every external dependency what happens when it is unavailable, and write it into `main/workflow`.
- Never swallow an error silently. Never leave half-written data: use transactions, or write to a temporary place and swap.
- Long work runs in the background, can be interrupted and can be started again without damage.

## Performance

- State the expected size (users, records, files, requests) in the project file and design for it, not for more.
- **Goals for the web:** Core Web Vitals in the good range for 75 % of visits: largest content within 2.5 s (LCP), reaction within 0.2 s (INP), layout shift at most 0.1 (CLS). A limit for the size of scripts is checked in CI.
- Usual means, in this order: avoid work, better query or index, load only what is needed, work in parallel, cache with a rule for expiry, work in the background, more resources.
- Measure before optimizing, and record the measurement that justifies an unusual solution.
- **NEVER** load an unlimited amount of data into memory.

## Observability

- Every component delivers structured logs, metrics and traces, and has a health check. Details: `deployment/monitoring`.

## Diagrams

- SVG as text, readable in light and dark themes, with a title. One diagram answers one question.
- A diagram never contains information that is missing in the text, and is updated in the same task.
