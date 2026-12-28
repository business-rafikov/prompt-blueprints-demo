# Gin

The rules in `coding/go` apply too. **MUST:** follow the [documentation](https://gin-gonic.com/en/docs/). Major version 1.

- `gin.New()` with own chosen middleware (`Recovery`, log with `slog`), not `gin.Default()` without thinking. In production `GIN_MODE=release`.
- **`SetTrustedProxies`** exactly to the own proxies, or `nil` without a proxy. By default all are trusted, and `ClientIP()` can be forged.
- `ShouldBind…` instead of `Bind…`: the latter answers with 400 itself. One central middleware converts errors to the common format.
- Binding into own input types, never into the type of the database, because otherwise foreign fields are written. Rules with `binding:"required,max=…"`; a number 0 or `false` counts as missing with `required`: use a pointer.
- After an error `c.Abort…` **and** `return`, because the function runs on otherwise.
- **`*gin.Context` is reused:** never into a goroutine or stored. Pass on `c.Request.Context()` and the values, or `c.Copy()`.
- Business logic does not know Gin: it receives context and values.
- Start through an own `http.Server` with time limits and clean stopping, not `r.Run()`.
- Uploads: set `http.MaxBytesReader`; `MaxMultipartMemory` limits only the memory, not the size.
