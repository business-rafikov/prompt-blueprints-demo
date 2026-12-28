# Svelte

The rules in `coding/javascript`, `coding/typescript` and `coding/html-css` apply too. **MUST:** follow the [documentation](https://svelte.dev/docs), above all *Best practices*.

- Runes (`$state`, `$derived`, `$props`), not the old `$:` and `export let`. `$effect` only for connecting with something outside, not for calculating values.
- No `{@html}` with foreign text.

## SvelteKit

- Data in `load` functions, changes with form actions, so that forms work without JavaScript too.
- Secrets only from `$env/static/private` or `$env/dynamic/private`; code for the server in `$lib/server`.
- No state at module level on the server, because it would be shared between users.
