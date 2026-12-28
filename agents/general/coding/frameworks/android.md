# Android

The rules in `coding/kotlin` apply too. **MUST:** follow the [architecture recommendations](https://developer.android.com/topic/architecture/recommendations), the [Compose guides](https://developer.android.com/develop/ui/compose/documentation), the [API guidelines for Compose](https://github.com/androidx/androidx/blob/androidx-main/compose/docs/compose-api-guidelines.md) for own components, and OWASP MASVS for security (`main/standards`). Mobile apps in general: `main/mobile`.

## Architecture and components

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

## Build and checks

- Kotlin, the Android Gradle Plugin, KSP and Compose have to match: check their compatibility tables before every update.
- Android Lint without a growing baseline.
- **Outdated, not for new code:** `android.kotlinOptions` (use `kotlin.compilerOptions`), the plugin `kotlin-android` with Android Gradle Plugin 9 or higher (Kotlin is built in), Kotlin synthetics, `LiveData` in new Kotlin code.
