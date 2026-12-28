# JavaScript libraries

The rules for all of them: `coding/general-rules`, *Frameworks and libraries*. An entry is not a permission: each new library needs approval.

| Name | Used for | Standard to keep |
|---|---|---|
| Prisma, Drizzle, TypeORM | Database | Documentation of the ORM; raw SQL only with its parameters |
| Zod, Valibot | Checking of input | One schema as the source of types and validation |
| Vite, ESLint, Prettier | Build, checks, format | Official configuration of the framework; ESLint with the *flat config* |
| Vitest, Jest, Playwright | Tests | Playwright: [best practices](https://playwright.dev/docs/best-practices), search by role and name, no fixed waiting |
| jQuery | Only existing pages | Not for new code |

Types come from the package itself or from `@types/…`.
