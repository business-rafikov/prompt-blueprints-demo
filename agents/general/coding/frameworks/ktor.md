# Ktor

The rules in `coding/kotlin` apply too. **MUST:** follow the [documentation](https://ktor.io/docs/) of the installed version.

- Functions that concern many routes are plugins. Routes are grouped by subject in functions of their own (`fun Route.orders()`).
- Errors become answers in one place (`StatusPages`), without internal details.
- Login and rights through the plugin for authentication around the routes, not inside each one.
- The client is created once, reused and closed, with time limits.
- Tests with `testApplication`.
