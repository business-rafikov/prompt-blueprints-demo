# Nuxt

The rules in `coding/frameworks/vue` apply too. **MUST:** follow the [documentation](https://nuxt.com/docs) of the installed version.

- Folders with automatic import as the framework intends.
- `useFetch` and `useAsyncData` for data, so that it is not loaded twice; `$fetch` for actions of the user.
- `useState` instead of variables outside components, because these would be shared between users on the server.
- Secrets only in the private part of `runtimeConfig`; everything in `runtimeConfig.public` is visible to everyone.
- Every address in `server/` is a public endpoint: check login, right and input (`readValidatedBody`, `getValidatedQuery`).
