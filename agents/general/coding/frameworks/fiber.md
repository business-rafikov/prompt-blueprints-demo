# Fiber

The rules in `coding/go` apply too. **MUST:** follow the [documentation](https://docs.gofiber.io/). Major version 3 for new projects.

- **Based on fasthttp, not on `net/http`.** Many libraries, middleware and tools fit only through adapters, and HTTP/2 needs a proxy in front. Choose it only if a measurement shows that the router is the limit; usually it is the database.
- **Values from the context are reused after the handler:** texts and bytes from `c.Params`, `c.Body`, `c.Get` and others must not be stored, put into a map or passed to a goroutine without a copy (`strings.Clone`, `utils.CopyString`), or set `Immutable: true`. Otherwise **data of another user can appear.** This is the most important rule here.
- In version 3 `fiber.Ctx` is an interface, and reading uses `c.Bind()`. Examples for version 2 (`*fiber.Ctx`, `BodyParser`) are outdated.
- Set `BodyLimit`, `ReadTimeout`, `WriteTimeout` and `IdleTimeout`; the time limits are off by default.
- `TrustProxy` only with the exact list of own proxies.
- One central `ErrorHandler` without internal details. Middleware `recover`, because a panic otherwise ends the program.
- `Prefork` not in containers: several instances do the same more clearly.
- It uses `unsafe`: before a new version of Go check whether Fiber supports it.
