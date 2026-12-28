# JavaScript

**MUST:** follow ECMAScript and MDN, and for a framework or Node.js the official documentation. Feature choice: `main/standards`, *Web*.

## Basics

- New projects use TypeScript. Plain JavaScript only in small scripts or existing code, checked with JSDoc types where useful.
- ES modules, `const` by default, `let` when needed, never `var`. Compare with `===`.
- ESLint and a formatter; one package manager with a committed lock file.
- `async`/`await`; every promise is awaited or its error is handled.

## Security

- Never `eval`, and never insert foreign text through `innerHTML` or its framework equivalents without sanitizing.
- Everything sent to the browser is public: no secrets, and no check that exists only there.
- `crypto.getRandomValues()` or `crypto.randomUUID()` for anything secret or unique, never `Math.random()`.
- Objects built from foreign keys: `Map` or `Object.create(null)`, and never merge foreign objects deeply without a protected library, because of prototype pollution.
- `postMessage` with an exact target address; the receiver compares `event.origin` exactly.
- Files from foreign servers have a fixed version and an `integrity` value, or better are delivered by ourselves.

## Performance

- Remove listeners, timers and subscriptions when a component disappears.
- No work longer than about 50 ms on the main thread: divide it or use a worker. Independent waiting runs at the same time (`Promise.all`), with a limit for many tasks.
- Read and change the layout of the page in separate groups. Import only what is used, and load the rest when it is needed.

## Node.js

- A version with long-term support. No blocking calls (`…Sync`) while answering requests.
- An unexpected error ends the process cleanly, and the environment starts it again. On `SIGTERM` finish running requests first.
- Install in CI with the lock file only (`npm ci`), without installation scripts of packages that do not need them.

## Frameworks and standard libraries

The rule for all of them: `coding/general-rules`, *Frameworks and libraries*.

| Name | Used for | Standard to keep |
|---|---|---|
| React, Next.js, React Router, React Native, Expo | Interfaces, applications | `coding/react` |
| Vue, Nuxt, Pinia | Interfaces, applications | `coding/vue` |
| Angular | Large interfaces | [Style guide](https://angular.dev/style-guide), [security](https://angular.dev/best-practices/security): standalone components, signals, `inject()`, `@if` and `@for`; TypeScript always; no `bypassSecurityTrust…` with foreign text |
| Svelte, SvelteKit | Interfaces, applications | [Documentation](https://svelte.dev/docs), *Best practices*: runes (`$state`, `$derived`), not the old `$:`; no `{@html}` with foreign text |
| Astro | Websites with much content | [Documentation](https://docs.astro.build/): JavaScript only where the page needs it |
| Express | APIs | [Security](https://expressjs.com/en/advanced/best-practice-security.html) and [performance](https://expressjs.com/en/advanced/best-practice-performance.html) guides: Helmet, error handler as the last one, limits for the body |
| Fastify | APIs | [Documentation](https://fastify.dev/docs/latest/): schema for input and output of every route, plugins with encapsulation |
| NestJS | Large servers | [Documentation](https://docs.nestjs.com/): modules, providers, DTO with a global `ValidationPipe` (`whitelist`), guards for rights |
| Prisma, Drizzle, TypeORM | Database | Documentation of the ORM; raw SQL only with its parameters |
| Zod, Valibot | Checking of input | One schema as the source of types and validation |
| Vite, ESLint, Prettier | Build, checks, format | Official configuration of the framework; ESLint with the *flat config* |
| Vitest, Jest, Playwright | Tests | Playwright: [best practices](https://playwright.dev/docs/best-practices), search by role and name, no fixed waiting |
| jQuery | Only existing pages | Not for new code |
