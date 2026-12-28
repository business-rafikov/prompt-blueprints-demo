# Fastify

The rules in `coding/javascript` and `coding/typescript` apply too. **MUST:** follow the [documentation](https://fastify.dev/docs/latest/).

- A schema for input **and** output of every route. The schema of the output keeps internal fields inside.
- Schemas are code: **NEVER** build them from foreign input.
- Parts are plugins; their encapsulation is broken only on purpose, for things needed everywhere.
