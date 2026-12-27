# Architecture

Describes the components, what each is responsible for, how they depend on each other and the technology used. Text may be accompanied by diagrams in SVG format.

## Structure
- Choose the simplest structure that meets the known requirements. Several services, a queue, a cache or a plugin system need a reason that exists today.
- Each component has one responsibility and a defined interface. Dependencies go in one direction, without cycles.
- Business rules do not depend on the framework, the database, the UI or an external service. These are connected at the edges, so that they can be replaced and tested.
- An external service is called through one adapter of our own, never directly from many places.
- Rules that protect data or money are enforced on the side the user cannot change (server, database), never only in the client.

## Technology
- Use current stable versions with long support. Check the real current version instead of relying on memory.
- Ready solutions before own code, and no deprecated features: `coding`, *Generated code*.
- **NEVER** implement own cryptography, password storage or session handling.
- **NEVER** use pre-release versions in production without approval.

## Public interfaces (API, events, file formats)
- Describe them in a machine-readable form where one exists (OpenAPI, JSON Schema, Protocol Buffers).
- A released interface stays compatible: add, do not rename or remove. A breaking change gets a new version and a transition period agreed with the user.
- Validate every input at the boundary. Errors have a stable code, a clear message and the right status, without internal details.
- Lists are always paged and have a maximum size.
- Operations that may be repeated, such as payments or webhooks, are idempotent.

## Failure
- Every call over a network has a timeout. Retry only what is safe to repeat, a limited number of times, with growing pauses.
- Decide for every external dependency what happens when it is unavailable, and write it into `main/workflow`.
- Never swallow an error silently. Never leave half-written data: use transactions, or write to a temporary place and swap.
- Long work runs in the background, can be interrupted and can be started again without damage.

## Performance
- State the expected size (users, records, files, requests) in the project file and design for it, not for more.
- Measure before optimizing, and record the measurement that justifies an unusual solution.
- **NEVER** load an unlimited amount of data into memory.

## Observability
- Structured logs with time, level, component and an identifier that connects the entries of one request.
- A running system has a health check, and somebody is notified about failures that need action.
- What must not be logged: `main/privacy`.

## Diagrams
- SVG as text, readable in light and dark themes, with a title. One diagram answers one question.
- A diagram never contains information that is missing in the text, and is updated in the same task.
