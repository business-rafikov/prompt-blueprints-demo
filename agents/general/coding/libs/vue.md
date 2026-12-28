# Vue libraries

The rules for all of them: `coding/general-rules`, *Frameworks and libraries*. An entry is not a permission: each new library needs approval.

| Name | Used for | Standard to keep |
|---|---|---|
| Vue Router | Routing | [Documentation](https://router.vuejs.org/): named routes, loaded when needed, guards only for convenience, rights on the server |
| Pinia | Shared state | [Documentation](https://pinia.vuejs.org/), and `coding/frameworks/vue`, *Reuse and state* |
| VueUse | Ready composables | Before own ones for the browser's functions |
| Vuetify, PrimeVue, Quasar, Element Plus | Components | One of them; adapted by its theme, not by overwriting its internal classes |
| Vue Test Utils, Vitest | Tests | [Testing guide](https://vuejs.org/guide/scaling-up/testing.html) |
