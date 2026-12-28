# Kotlin

**MUST:** follow the official guides:

- all code: [coding conventions](https://kotlinlang.org/docs/coding-conventions.html);
- libraries: [API guidelines](https://kotlinlang.org/docs/api-guidelines-introduction.html);
- Android: `coding/frameworks/android`.

## Language

- `val` before `var`; read-only types (`List`, `Map`) in interfaces. Mutable collections and flows stay private.
- `!!` is not used: `?.`, `?:`, `requireNotNull` with a message, or a better type. `lateinit` only where a framework sets the value.
- Values from Java have unknown nullability (`String!`): give them an explicit type at the boundary.
- `data class` for values, `value class` for identifiers and units, `sealed interface` with `when` without `else` for alternatives, so that the compiler reports a missing case.
- `data class` prints all fields in `toString()`: no secrets or personal data in classes that can reach a log.
- Named arguments for several values of the same type and for Boolean. Default values instead of overloads.
- Scope functions (`let`, `apply`, `run`, `also`, `with`) are not nested.
- `require` for wrong arguments, `check` for wrong state. Expected failures are part of the result type, not an exception.
- `BigDecimal` or whole numbers of the smallest unit for money, created from text, compared with `compareTo`.
- `kotlin.time` and `kotlinx-datetime` or `java.time`; never `java.util.Date` or `SimpleDateFormat`.
- `SecureRandom` for keys and tokens, never `kotlin.random.Random`.
- `kotlinx.serialization` for new code; never Java serialization of foreign data.
- Libraries: explicit API mode and a check of binary compatibility.

## Coroutines

- Structured: every coroutine belongs to a scope that ends. **NEVER** `GlobalScope`; no `runBlocking` except in `main` and tests of blocking code.
- **`CancellationException` is always passed on.** `catch (e: Exception)` and `runCatching` around suspending calls swallow it: catch exact types, or rethrow it first.
- Suspending functions can be called from the main thread: the class that blocks changes the dispatcher itself with `withContext`. Dispatchers are passed in, not fixed, so that tests can replace them.
- Long calculations call `ensureActive()`. Cleaning up that suspends runs in `withContext(NonCancellable)`.
- One-time results are `suspend` functions, streams are `Flow`. `StateFlow` for state; outside only the read-only type is visible.
- Independent parts use `supervisorScope`, connected ones `coroutineScope`. Exceptions of `async` appear only at `await`.
- Shared state: `Mutex`, `update {}` or one owner. `synchronized` is never held across a suspension.
- Tests with `runTest` and a test dispatcher, without real waiting.

## Server

- Blocking drivers run on a dispatcher of their own with a limited size.
- Validate input at the boundary. Database access with parameters only (`coding/sql`).

## Multiplatform

- Common code contains rules and data access. `expect`/`actual` only for small differences; otherwise an interface with implementations.
- Test every target platform. Check that each library supports all targets.

## Build and checks

- Gradle with Kotlin DSL, wrapper with checksum, version catalog (`libs.versions.toml`), locked or verified dependencies.
- **Outdated, not for new code:** `kapt` (use KSP).
- Read the compatibility guide before every update of Kotlin, and check that KSP and other compiler plugins match.
- `allWarningsAsErrors`, ktlint for format, detekt with the rules for coroutines (not all are active by default).

## Frameworks and libraries

- **Frameworks:** `coding/frameworks/android`, `coding/frameworks/ktor`, `coding/frameworks/spring-boot`
- **Libraries:** `coding/libs/kotlin`
