# Go

**MUST:** follow [Effective Go](https://go.dev/doc/effective_go), the [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments) and the notes of the installed version. In case of doubt the style of the standard library counts.

## Basics

- `gofmt` decides about layout; `go vet`, Staticcheck and golangci-lint run in CI. `go fix` replaces outdated patterns after a new version.
- **Two versions are supported at a time** (state: 1.27 and 1.26, a new one every February and August). `go.mod` names the version and the `toolchain`, and `go.sum` belongs to the repository.
- **Standard library first:** it covers HTTP server with routes and methods, JSON, logging, encryption, templates, tests. Libraries only for what is missing.
- Simple code: no patterns from other languages (deep inheritance, containers for dependencies, getters for everything). Generics only if they really save repetition.
- Structure: `cmd/<program>` for the start, `internal/` for everything not meant for others. Packages by subject with short names, no `utils` or `common`.
- Interfaces are small and defined by the package that **uses** them. Accept interfaces, return concrete types.
- No changeable global variables and no work in `init()`. Dependencies are passed as parameters and connected in `main`.

## Errors

- Check every error. Pass it on with context: `fmt.Errorf("load order %s: %w", id, err)`; compare with `errors.Is` and `errors.As`, never by text.
- Either treat **or** pass on, not log at every level.
- `panic` only for errors in the program itself, never for input. At the border of the server a middleware catches it.
- Errors of `Close`, `Flush`, `Commit` and `rows.Err()` count too, because data can get lost there.
- A `nil` pointer in an interface is not `nil`: return `nil` directly.

## Simultaneous work

- **Every goroutine has an owner, an end and a way to report errors.** Usually `sync.WaitGroup.Go` or `errgroup` with a limit, not a `go func()` without control.
- `context.Context` is the first parameter of everything that waits, is passed on and never stored in a structure. It carries time limits and cancelling, no optional parameters.
- The writer closes the channel, once. `select` with `ctx.Done()` for everything that can block.
- Shared data is protected by `sync.Mutex` or passed through a channel. A map is not safe with simultaneous writing: the program stops.
- **Tests run with `-race`** in CI. Leaking goroutines are found with the profile `goroutineleak` (from 1.27).

## Security

- **HTTP server:** never `http.ListenAndServe` directly. Own `http.Server` with `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`, `IdleTimeout`; `http.MaxBytesReader` for the body; clean stopping with `Shutdown`.
- **HTTP client:** never `http.DefaultClient`, which has no time limit. Reuse one client, close the body, limit the amount read. Foreign addresses: check the target when connecting (`security/security`).
- `http.CrossOriginProtection` against changing requests from foreign pages if cookies are used.
- `html/template` for HTML, never `text/template`. SQL only with parameters. `exec.CommandContext` with a list of arguments, no shell.
- **Files with foreign names** through `os.Root`, which does not permit leaving the folder.
- `crypto/rand` for tokens, never `math/rand`. No `InsecureSkipVerify`.
- JSON: for new code `encoding/json/v2` (from 1.27), which refuses double keys and invalid text; with `RejectUnknownMembers` for own interfaces. Check the contents afterwards.
- `net/http/pprof` only on an internal address, never on the public server.
- `unsafe` and cgo only with a decision.
- **`govulncheck`** in CI reports only gaps that the program really reaches.

## Time, numbers, data

- Money as whole numbers of the smallest unit or with a decimal library, never `float64`.
- Watch overflow when converting (`int` to `int32`) and in calculations with foreign numbers.
- `slices.Clone` before keeping a part of a foreign slice; `append` can change the original.
- Empty values cannot be told apart from missing ones: pointer or `omitzero` where the difference matters.

## Build

- One static file: `CGO_ENABLED=0 go build -trimpath`, version from the build information. Image: `environment/containers` (distroless or `scratch`, with certificates and time zones).
- `go mod tidy -diff` and `go mod verify` in CI. Tools of the project stand in `go.mod` as `tool`.
- Private modules: `GOPRIVATE`, so that names do not reach the public server.
- In containers the number of threads follows the limit for processors by itself; set `GOMEMLIMIT` somewhat below the limit for memory.

## Tests

- Tables of cases with `t.Run`; `t.Context()`, `t.TempDir()`, `t.Cleanup()`; `httptest` for HTTP. Tests of the public behaviour in the package `<name>_test`.
- Waiting and time with `testing/synctest` instead of `time.Sleep`.
- **Fuzz tests** for everything that reads foreign formats. Benchmarks with `b.Loop()`, compared with `benchstat`.
- Own small imitations instead of generated mocks; real databases with containers.

## Frameworks and libraries

- **First choice for HTTP is `net/http`** with `http.ServeMux`, which knows methods and parameters: `mux.HandleFunc("GET /orders/{id}", h)`, `r.PathValue("id")`. A framework needs a reason, for example many routes with common binding and validation.

| Choice | Suitable for |
|---|---|
| `net/http` | Services, few dependencies, long life |
| `coding/frameworks/chi` | The same with groups and middleware; remains compatible with `net/http` |
| `coding/frameworks/gin` | Most used; binding, validation, large choice of extensions |
| `coding/frameworks/echo` | Similar, with central treatment of errors |
| `coding/frameworks/fiber` | Very high load with short answers; **not based on `net/http`** |

- **Libraries:** `coding/libs/go`
