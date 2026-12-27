# TypeScript

The rules for *Javascript* apply too.

- `strict: true`; also `noUncheckedIndexedAccess` in new projects.
- No `any`: use `unknown` and narrow it. `as` and `!` only with a comment explaining why it is safe.
- Data from outside is checked at runtime (schema library); a type alone checks nothing.
- States with alternatives are discriminated unions, with a check that all cases are handled.
- Types shared by client and server come from one source and are generated where possible.
