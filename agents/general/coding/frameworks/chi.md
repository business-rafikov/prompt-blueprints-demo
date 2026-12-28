# chi

The rules in `coding/go` apply too. **MUST:** follow the [documentation](https://go-chi.io/) and its examples. Major version 5.

- Only a router: handlers are ordinary `http.Handler`, so every middleware for `net/http` fits. Keep it this way, no own type of handler.
- Routes by subject in sub-routers (`r.Route`, `r.Mount`), each package registers its own.
- Order of middleware: request identifier, log, `Recoverer`, time limit, login, rights. Middleware is set before the routes.
- **Address of the client:** `middleware.RealIP` is deprecated, because the address can be forged. Use the `ClientIPFrom…` middleware that matches the own proxies, for example `ClientIPFromXFFTrustedProxies`, and read with `GetClientIP`; without a proxy `ClientIPFromRemoteAddr`.
- `middleware.Timeout` only cancels the context: the handler must respect it. Limits of `http.Server` are still necessary.
- Read parameters with `chi.URLParam` and check them at once.
- No validation, no binding: a small own function that limits size, reads JSON and checks, used by all handlers.
