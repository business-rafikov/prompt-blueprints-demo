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

## Frameworks and libraries

- **Frameworks:** browser: `coding/frameworks/react`, `coding/frameworks/next-js`, `coding/frameworks/vue`, `coding/frameworks/nuxt`, `coding/frameworks/angular`, `coding/frameworks/svelte`, `coding/frameworks/astro`; mobile: `coding/frameworks/react-native`; server: `coding/frameworks/express`, `coding/frameworks/fastify`, `coding/frameworks/nestjs`
- **Libraries:** `coding/libs/javascript`, with React also `coding/libs/react`, with Vue also `coding/libs/vue`
