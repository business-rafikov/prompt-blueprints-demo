# Javascript

- New projects use TypeScript. Plain JavaScript only in small scripts or existing code, checked with JSDoc types where useful.
- ES modules, `const` by default, `let` when needed, never `var`. Compare with `===`.
- ESLint and a formatter; one package manager with a committed lock file.
- `async`/`await`; every promise is awaited or its error is handled.
- Never `eval`, and never insert foreign text through `innerHTML` or its framework equivalents without sanitizing.
- Everything sent to the browser is public: no secrets, and no check that exists only there.
- Remove listeners, timers and subscriptions when a component disappears.
