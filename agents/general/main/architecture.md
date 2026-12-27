# Architecture

Describes the components, what each is responsible for, how they depend on each other and the technology used. Text may be accompanied by diagrams in SVG format.

## Structure
- Choose the simplest structure that meets the known requirements. Several services, a queue, a cache or a plugin system need a reason that exists today.
- Each component has one responsibility and a defined interface. Dependencies go in one direction, without cycles.
- Business rules do not depend on the framework, the database, the UI or an external service. These are connected at the edges, so that they can be replaced and tested.
- An external service is called through one adapter of our own, never directly from many places.
- Rules that protect data or money are enforced on the side the user cannot change (server, database), never only in the client.

## Growth
- **Start as one application with clear modules.** Each module owns its data (`data/general-rules`) and is used only through its interface. This is quick to build and can be divided later.
- A separate service needs a reason that exists: very different load, own team, other technology, or isolation for security. Not only the size of the code.
- Between services: a call if the answer is needed at once, otherwise an event. No long chains of calls that wait for each other.
- After repeated failures, a foreign service is not called for some time (*circuit breaker*). Its slowness must not use up all connections (separate limits).
- The application keeps no state between requests, so that several copies can run.
- Prefer one database that can do several things (for example PostgreSQL with extensions) to many special ones.
- Before a high load (season, campaign), a load test with realistic data is done.

## Technology
- Use current stable versions with long support. Check the real current version instead of relying on memory.
- Ready solutions before own code, and no deprecated features: `coding/generated-code`.
- **NEVER** implement own cryptography, password storage or session handling.
- **NEVER** use pre-release versions in production without approval.

## Public interfaces (API, events, file formats)
- Describe them in a machine-readable form where one exists (OpenAPI, JSON Schema, Protocol Buffers).
- A released interface stays compatible: add, do not rename or remove. A breaking change gets a new version and a transition period agreed with the user.
- Validate every input at the boundary. Errors have a stable code, a clear message and the right status, without internal details; for HTTP in the format of RFC 9457.
- HTTP methods and status codes as in RFC 9110: `GET` changes nothing, `PUT` and `DELETE` can be repeated. REST with JSON is the usual choice; gRPC between services or GraphQL needs a reason. Version in the address (`/v1/`).
- Lists are always paged and have a maximum size.
- Repeated requests: `data/transactions`, *Same request, one effect*.

## Failure
- Every call over a network has a timeout. Retry only what is safe to repeat, a limited number of times, with growing pauses.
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
- Every component delivers structured logs, metrics and traces, and has a health check. Details: `main/monitoring`.

## Diagrams
- SVG as text, readable in light and dark themes, with a title. One diagram answers one question.
- A diagram never contains information that is missing in the text, and is updated in the same task.
