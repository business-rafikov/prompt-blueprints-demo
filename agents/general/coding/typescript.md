# TypeScript

The rules in `coding/javascript` apply too. **MUST:** follow the TypeScript Handbook and its *Do's and Don'ts*.

- `strict: true`; also `noUncheckedIndexedAccess` in new projects.
- `typescript-eslint` with the rule sets `strictTypeChecked` and `stylisticTypeChecked`.
- `string`, `number`, `object`, never `String`, `Number`, `Object` as types.
- No `any`: use `unknown` and narrow it. `as` and `!` only with a comment explaining why it is safe.
- Data from outside is checked at runtime (schema library); a type alone checks nothing.
- States with alternatives are discriminated unions, with a check that all cases are handled.
- Types shared by client and server come from one source and are generated where possible.

## Frameworks and standard libraries

The rule for all of them: `coding/general-rules`, *Frameworks and libraries*.

| Name | Used for | Standard to keep |
|---|---|---|
| Frameworks and libraries | All | `coding/javascript`, *Frameworks and standard libraries*, always with types from the package itself or `@types/…` |
| typescript-eslint | Checks | Rule sets `strict-type-checked` or `recommended-type-checked` |
