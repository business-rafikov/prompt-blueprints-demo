# TypeScript

The rules for *Javascript* apply too.

- `strict: true`; also `noUncheckedIndexedAccess` in new projects.
- `typescript-eslint` with the rule sets `strict-type-checked` and `stylistic-type-checked`.
- `string`, `number`, `object`, never `String`, `Number`, `Object` as types.
- No `any`: use `unknown` and narrow it. `as` and `!` only with a comment explaining why it is safe.
- Data from outside is checked at runtime (schema library); a type alone checks nothing.
- States with alternatives are discriminated unions, with a check that all cases are handled.
- Types shared by client and server come from one source and are generated where possible.
