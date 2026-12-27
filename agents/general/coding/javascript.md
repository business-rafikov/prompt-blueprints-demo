# Javascript

- New projects use TypeScript. Plain JavaScript only in small scripts or existing code, checked with JSDoc types where useful.
- ES modules, `const` by default, `let` when needed, never `var`. Compare with `===`.
- ESLint and a formatter; one package manager with a committed lock file.
- `async`/`await`; every promise is awaited or its error is handled.
- Never `eval`, and never insert foreign text through `innerHTML` or its framework equivalents without sanitizing.
- Everything sent to the browser is public: no secrets, and no check that exists only there.
- `crypto.getRandomValues()` or `crypto.randomUUID()` for anything secret or unique, never `Math.random()`.
- Objects built from foreign keys: `Map` or `Object.create(null)`, and never merge foreign objects deeply without a protected library, because of prototype pollution.
- `postMessage` with an exact target address; the receiver compares `event.origin` exactly.
- Browser features: `main/standards`, *Web*. Files from foreign servers have a fixed version and an `integrity` value, or better are delivered by ourselves.
- Remove listeners, timers and subscriptions when a component disappears.
