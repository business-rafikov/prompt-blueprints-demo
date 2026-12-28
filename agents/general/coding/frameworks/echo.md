# Echo

The rules in `coding/go` apply too. **MUST:** follow the [documentation](https://echo.labstack.com/docs). **Major version 5** for new projects. Version 4: bug fixes until the end of 2026, security fixes until the end of 2027; plan the change with the official list of changes.

- In version 5 a handler receives `*echo.Context` (a structure, no longer an interface), and the log is `slog`. Examples for version 4 do not compile.
- Handlers **return** errors; one central `HTTPErrorHandler` makes the answer in the common format and shows no internal details.
- `Bind` reads address, query and body into the same structure: use own input types, so that nobody can set fields such as `role`. Then validate through the registered `Validator`.
- Set how the address of the client is determined (`IPExtractor`) to match the own proxies.
- Middleware: recovery, request identifier, log, `BodyLimit`, time limit, secure headers, CORS with an exact list. Limits for requests of the built-in store count only per instance.
- The context is not used after the end of the handler or in goroutines.
- Echo Pro is a separate paid product: `business/legal`, *Licenses*.
