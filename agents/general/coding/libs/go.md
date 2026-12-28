# Go libraries

The rules for all of them: `coding/general-rules`, *Frameworks and libraries*. An entry is not a permission: each new library needs approval. First check whether the standard library is sufficient (`coding/go`).

## In the standard library

| Task | Package | Instead of |
|---|---|---|
| Routes | `net/http` | gorilla/mux |
| Logs | `log/slog` | Logrus |
| Identifiers | `uuid` (from Go 1.27), `NewV7` for keys of tables | google/uuid |
| Errors with context | `errors`, `fmt.Errorf` with `%w` | pkg/errors |
| Lists, maps | `slices`, `maps`, `iter` | Collections of helpers |
| JSON | `encoding/json/v2` (from Go 1.27) | Faster foreign libraries without a measurement |
| Files in the program | `embed` | Generators |

## Libraries

| Name | Used for | Standard to keep |
|---|---|---|
| **pgx** 5 | PostgreSQL | `pgxpool` with limits; `pgx.CollectRows`; rows always closed |
| go-sql-driver/mysql | MySQL, MariaDB | `parseTime=true`; `SetMaxOpenConns`, `SetConnMaxLifetime` |
| **sqlc** | Typed code from written SQL | First choice for clear queries. Generated files are in the repository and checked in CI |
| **GORM** | Object mapping | Always `WithContext`; check `.Error`; `Updates` with a structure ignores empty values; no text from outside in `Where`, `Order` or `Select`; no `AutoMigrate` in production; watch queries per row (`Preload`) |
| ent, Bun | Object mapping with generated types; close to SQL | One way per project |
| goose, golang-migrate | Migrations | As a separate step of the delivery, not at the start of each instance |
| **gRPC**, Connect | Calls between services | Time limit for each call; compatible changes of the `.proto` files, checked with Buf. Connect also works with browsers and `net/http` |
| oapi-codegen, gqlgen | OpenAPI; GraphQL | The description is the source; GraphQL with limits for depth and cost |
| validator 10 | Validation by tags | `WithRequiredStructEnabled`; business rules in code |
| **Cobra** | Command line | `RunE`, context, texts for help. For one or two options the package `flag` is enough |
| koanf, Viper | Configuration | Read once at the start into a typed structure and check it. Viper changes keys to lower case |
| zap, zerolog | Logs with very high load | Only after measuring; otherwise `slog` |
| **OpenTelemetry** | Traces, metrics | `deployment/monitoring`; end each span with `defer` |
| go-redis 9, valkey-go | Redis, Valkey | `data/key-value`; `redis.Nil` is not an error |
| franz-go, kafka-go | Kafka | `data/messaging`; commit only after processing |
| amqp091-go, nats.go | RabbitMQ; NATS | Confirmations, and connecting again by own code (amqp091) |
| River, Temporal | Background work in PostgreSQL; long processes | Tasks can be repeated |
| go-oidc, golang-jwt 5 | Login | go-oidc for foreign logins. JWT: fix the algorithm (`WithValidMethods`), check issuer, audience and expiry |
| shopspring/decimal | Exact decimals | Create from text, not from `float64` |
| errgroup, `x/time/rate` | Groups of goroutines; limits | `SetLimit`; limits count only per instance |
| **testify** | Checks in tests | `require` stops, `assert` continues. The standard package is enough for small projects |
| testcontainers-go, go.uber.org/mock | Real services in tests; imitations | Works with Podman: `environment/containers` |

**Not for new projects:** gorilla/mux (no new version since 2023, the standard library is sufficient), pkg/errors (unchanged since 2020), Logrus (only maintained), Wire (no longer maintained), golang/mock (replaced by `go.uber.org/mock`).
