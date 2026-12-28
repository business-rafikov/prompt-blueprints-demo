# Kotlin

**MUST:** follow the official guides:

- all code: [coding conventions](https://kotlinlang.org/docs/coding-conventions.html);
- libraries: [API guidelines](https://kotlinlang.org/docs/api-guidelines-introduction.html);
- Android: [architecture recommendations](https://developer.android.com/topic/architecture/recommendations) and [Compose guides](https://developer.android.com/develop/ui/compose/documentation), and OWASP MASVS for security (`main/standards`).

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

## Android

- **Layers:** UI, optional domain, data. The UI reads only through repositories. State flows down, events up.
- Jetpack Compose for new screens, one activity, Navigation 3. The `ViewModel` belongs to the screen, holds one immutable state and knows no `Context`, `Activity` or view. It is not passed to child components.
- Collect state with `collectAsStateWithLifecycle()`. What must survive the end of the process is in `SavedStateHandle` or storage.
- **Compose:** functions without side effects; effects only in `LaunchedEffect`, `DisposableEffect` and so on with correct keys; `remember` for expensive work; stable `key` in lazy lists; never write state that was already read in the same composition; every reusable component accepts a `Modifier`.
- Dependencies through the constructor, with Hilt in larger projects. Room and DataStore for storage; no `SharedPreferences` for new data.
- Work that must be finished: `WorkManager`. Foreground services only with a permitted type.
- **Secrets:** keys in the Android Keystore, which cannot be exported, used outside the main thread. `androidx.security:security-crypto` (`EncryptedSharedPreferences`) is deprecated: encrypt with a Keystore key. No API key in the app: everybody can read it there.
- **Openings to the outside:** `android:exported="false"` unless needed; data from intents and deep links is untrusted; `PendingIntent` is `FLAG_IMMUTABLE`; App Links are verified; `FileProvider` only with narrow paths.
- **WebView:** JavaScript, file access and `addJavascriptInterface` off unless needed; only own HTTPS addresses.
- No unencrypted connections (`usesCleartextTraffic="false"`). Rules for the backup exclude tokens. Screens with sensitive data set `FLAG_SECURE` if the threat model asks for it.
- Permissions are requested when they are needed, as few as possible; prefer the photo picker and other system dialogs without permission.
- Release versions use R8 and a Baseline Profile, and are tested in this form. Keep rules are as narrow as possible.
- `targetSdk` follows the requirement of the store. Texts are in resources.

## Server

- Ktor or Spring Boot with their official guides. Blocking drivers run on a dispatcher of their own with a limited size.
- Validate input at the boundary. Database access with parameters only (`coding/sql`).

## Multiplatform

- Common code contains rules and data access. `expect`/`actual` only for small differences; otherwise an interface with implementations.
- Test every target platform. Check that each library supports all targets.

## Frameworks and standard libraries

The rule for all of them: `coding/general-rules`, *Frameworks and libraries*.

| Name | Used for | Standard to keep |
|---|---|---|
| Jetpack Compose, Navigation, Lifecycle | Interface on Android | Section *Android*; [API guidelines for Compose](https://github.com/androidx/androidx/blob/androidx-main/compose/docs/compose-api-guidelines.md) for own components |
| Room, DataStore, WorkManager | Storage, background work | Official guides; Room: exported schemas and tested migrations |
| Hilt, Koin | Dependencies | Official guide; one of them |
| Coroutines, Flow, kotlinx.serialization, kotlinx-datetime | Base | Section *Coroutines*; before libraries of Java for the same purpose |
| Ktor | Server and client | [Documentation](https://ktor.io/docs/): plugins, routes in groups by subject |
| Spring Boot | Server | [Documentation](https://docs.spring.io/spring-boot/), *Structuring Your Code*: injection through the constructor, `@ConfigurationProperties`, Spring Security with everything forbidden by default |
| Retrofit, OkHttp, Coil | Network, pictures | One reused client with time limits |
| Exposed, jOOQ, Hibernate | Database on the server | Documentation of the library; Hibernate: no lazy loading outside the transaction |
| JUnit, Kotest, MockK, Turbine | Tests | Official guide; time and dispatchers controlled by `kotlinx-coroutines-test` |

## Build and checks

- Gradle with Kotlin DSL, wrapper with checksum, version catalog (`libs.versions.toml`), locked or verified dependencies.
- **Outdated, not for new code:** `kapt` (use KSP), `android.kotlinOptions` (use `kotlin.compilerOptions`), the plugin `kotlin-android` with Android Gradle Plugin 9 or higher (Kotlin is built in), Kotlin synthetics, `LiveData` in new Kotlin code.
- Kotlin, the Android Gradle Plugin, KSP and Compose have to match: check their compatibility tables before every update, and read the compatibility guide of the version.
- `allWarningsAsErrors`, ktlint for format, detekt with the rules for coroutines (not all are active by default), Android Lint without a growing baseline.
