# Vue

The rules in `coding/javascript`, `coding/typescript` and `coding/html-css` apply too. **MUST:** follow the official [style guide](https://vuejs.org/style-guide/) (priorities A and B completely, C as recommended, D with caution) and the documentation on vuejs.org for the installed version. Interface: `main/ui`. Security: `main/security`, *Web*.

## Basics

- Vue 3 with single-file components, `<script setup lang="ts">` and the Composition API. Existing Options API is not rewritten without need; one component does not mix both.
- New projects with `create-vue` (Vite), or Nuxt if rendering on the server is needed.
- Order in the file is the same everywhere. Component names consist of several words (`OrderList`), files are named the same way.
- Vapor Mode and other features marked as experimental or in advance versions are not used in production.

## Components

- `defineProps` with exact types and `defineEmits` with types. Props are **never** changed; the child sends an event or uses `defineModel`.
- `v-for` always with a stable `:key`, never the index if the order can change. `v-if` and `v-for` never on the same element: filter with `computed`.
- Only simple expressions in the template; everything else into `computed`.
- Styles are `scoped` or CSS modules, with class selectors.
- Communication through props and events; `provide`/`inject` with typed keys for deep trees; no `$parent`.
- Access to the page through `useTemplateRef`, only after mounting.

## Reactivity

- `ref()` as the usual form. `reactive()` loses the connection when it is destructured or replaced. Pass on with `toRefs` or a getter.
- `computed` has no side effects and does not change its sources.
- `watch` with named sources for side effects; `watchEffect` for simple cases. Not for calculating values. `deep: true` only with a reason, because it is expensive.
- After the first `await` in a `watchEffect`, further sources are not tracked. Outdated answers are cancelled with `onWatcherCleanup` or the `onCleanup` argument.
- Large, unchangeable data and foreign objects (maps, charts): `shallowRef` or `markRaw`.

## Reuse and state

- Composables begin with `use`, are called synchronously in `setup`, accept refs and getters (`toValue`), return a plain object of refs and clean up after themselves (`onScopeDispose`, `onUnmounted`). **No mixins.**
- **Pinia** for shared state, one store per topic, destructured with `storeToRefs`. State needed by one component stays there. Data from a server: loader of the framework or an established library.
- **Rendering on the server:** no state at module level, because it would be shared between users; a new app, router and store for every request. Browser interfaces only in `onMounted`. First output on both sides equal.
- Vue Router: components loaded late; guards help the user, but the server checks the rights.

## Security

- **NEVER** use foreign text as a component template, and never mount Vue on page parts that contain foreign content from the server: templates are executed.
- `v-html` only with a maintained sanitizer in one place of the project. Foreign addresses in `:href` and `:src` are checked (never `javascript:`), foreign `:style` only as an object with permitted properties, no foreign object in `v-bind="data"`.
- Variables with the prefix `VITE_` or in Nuxt's `runtimeConfig.public` are visible to everyone: `main/environment`, *Web applications*.

## Outdated, not for new code

Vue 2 (no support since the end of 2023), Vue CLI, Vuex, Vetur, mixins, filters, `$on`/`$off`, `$listeners`, `.native`, `@vue/test-utils` 1.

## Frameworks and standard libraries

The rule for all of them: `coding/general-rules`, *Frameworks and libraries*.

| Name | Used for | Standard to keep |
|---|---|---|
| Nuxt | Applications with a server | [Documentation](https://nuxt.com/docs): folders with automatic import, `useFetch` and `useAsyncData` for data, `useState` instead of variables outside components |
| Vue Router | Routing | [Documentation](https://router.vuejs.org/): named routes, loaded when needed, guards only for convenience, rights on the server |
| Pinia | Shared state | [Documentation](https://pinia.vuejs.org/), section *Reuse and state* |
| VueUse | Ready composables | Before own ones for the browser's functions |
| Vuetify, PrimeVue, Quasar, Element Plus | Components | One of them; adapted by its theme, not by overwriting its internal classes |
| Vue Test Utils, Vitest | Tests | [Testing guide](https://vuejs.org/guide/scaling-up/testing.html) |

## Checks and tests

- `eslint-plugin-vue` with its recommended rules and the accessibility rules, `vue-tsc --noEmit` in CI (Vite itself does not check types), formatter.
- Vitest with Vue Test Utils or Testing Library: visible behaviour, props and events, not internal variables. Browser tests for the most important paths.
