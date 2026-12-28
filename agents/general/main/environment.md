# Environment

How a web application or mobile app gets the values that differ between **development, testing and production**: `.env` files, properties files, environment variables and build settings. What belongs in the configuration at all: `main/build-logic`, *Configuration*. Secrets: `main/security`.

## The most important distinction

| Where the code runs | Who can read its values | Values arrive |
|---|---|---|
| **Server** | Only we | At the start; can be changed by a restart |
| **Browser** | Every visitor | Built in, or loaded at the start |
| **Mobile app** | Everybody who installs it, even if the code is obfuscated | Built in; can be changed only by an update or loaded from the server |

**NEVER** put a secret into the browser or an app: no key of an AI provider, database, payment or mail service, no signing key. The browser and the app call our server, and the server uses the secret. Hiding, dividing or encrypting it in the app does not help.

Public identifiers (for example of a map or push service) may be included, if the provider intends this **and** they are restricted at the provider to our domain or app signature, to the needed functions, and to an amount.

## Rules for all projects

- **Three environments with fixed names:** `development`, `testing`, `production`, the same in all files, programs and documents. Automatic tests on the own computer use values of their own, never those of an environment.
- **The environment is not the build mode.** Testing uses the same optimized build as production. No checks such as `if (environment == "production")` in business code: use a named setting for each difference.
- **NEVER** connect development or testing with the database, payment or mail service of production. The program refuses the start if it recognizes such a mixture.
- **A missing value stops the start or build** with the name of the key. There is no silent replacement, least of all by a value of production or an unsafe one.
- **All values arrive as text.** `"false"` and `"0"` count as true in many languages. Convert and check type, range and address in one place, with a schema.
- Names in upper case with a common beginning and the unit: `APP_DATABASE_URL`, `APP_REQUEST_TIMEOUT_SECONDS`. Public values are recognizable by name.
- The project file has one table of all keys. A new key is added in the same task to the table, the example file, the check at the start and all environments.
- A running program shows its environment and version, but **NEVER** its complete configuration, neither in logs nor on error pages.

## Files and git

| File | Content | In git |
|---|---|---|
| `.env.example` | All keys with safe sample values and a comment | Yes |
| `.env`, `.env.local`, `.env.*.local` | Own values of a developer | **NEVER** |
| `.env.development`, `.env.testing`, `.env.production` | Only if the framework needs them, and then only public values | Yes, without secrets, each allowed by its own line in `.gitignore` |
| `application.properties`, `application-<environment>.properties` | Settings without secrets | Yes |
| `gradle.properties` in the project | Build settings without secrets | Yes |
| `local.properties`, `keystore.properties`, `*.jks`, `*.keystore`, `*.p12`, `*.p8`, `*.mobileprovision` | Paths, passwords and keys of one computer | **NEVER** |

- `.gitignore` excludes these files from the first commit (`dev/git`, *Files that git ignores*); the pre-commit hook refuses them (`dev/automatic-checks`). They are also excluded from container images and from the public folder of the web server.
- Files with secrets are readable only by their owner (`0600`). Colleagues receive values through the password manager, not as a file by mail or messenger.
- An agent does not read or display the values in these files; it checks only which keys exist.
- **Order,** the later wins: default in the code, file of the environment, local file, real environment variable. Frameworks differ: check the documentation, and state the real order in the project file.
- Write values with spaces, `#`, `$` or line breaks in quotation marks, and test them: programs read `.env` files differently. **NEVER** load them with `source` if others can change them (`coding/shell`).
- Text in properties files is UTF-8. Older Java functions expect ISO-8859-1: state the encoding when reading.

## Web applications

**Server**

- In production, no `.env` file lies on the server: the platform, systemd or the container passes ordinary values, and the secret store passes secrets, preferably as files.
- The same artifact or image runs in all environments. Only the values differ.
- The configuration is read once at the start into an object that cannot be changed. Other code receives it from there and does not read environment variables itself.
- Files with settings are not reachable by address. Check `/.env` from outside after every first deployment.

**Browser**

- Frameworks build in every value with a certain beginning: `VITE_`, `NEXT_PUBLIC_`, `NUXT_PUBLIC_`, `EXPO_PUBLIC_`. **NEVER** give a secret such a name, not even for a trial.
- Built-in values are fixed when building. To test and publish the same artifact (`main/release`), load the values that differ when the page starts, for example from `/config.json` without a long cache, or let the server insert them. If they are built in nevertheless, each environment has its own build, and the project file says so.
- After building for production, search the result for known secrets, internal addresses and names of test systems. This is an automatic check.

## Mobile apps

- **Each environment is an app of its own** with a separate identifier, name and icon (for example `com.example.app.testing`), so that all can be installed side by side and never share data.
- Address of the server, environment and public identifiers are set by the build variant, not chosen by hand in the code. The published version contains no switch to another environment and no addresses of test systems.
- An installed version stays in use for years. Therefore values that may change (limits, switches, texts, minimum version) come from our server, are checked, and have safe defaults for the time without a connection. Such values never switch off a protection.
- The app can ask old versions to update.

**Android**

- Environments are product flavors with `applicationIdSuffix`; `debug` and `release` remain build types. Values go into `BuildConfig` fields or resources. `BuildConfig` must be switched on in current versions of the Android Gradle Plugin (`buildFeatures`).
- Secrets for building (signing, private package sources) are in `~/.gradle/gradle.properties`, in `keystore.properties` outside git, or in the secret store of the CI. `local.properties` is only for the path of the SDK and own values.
- **A value from `local.properties` that is written into `BuildConfig` is in the app and therefore public.** Keeping the file out of git does not make it secret.
- Service files such as `google-services.json` exist once per flavor.

**iOS**

- Environments are build configurations with one `.xcconfig` file each and a scheme for each. Values reach the code through `Info.plist`.
- In `.xcconfig`, `//` begins a comment and cuts off addresses: store the name of the server without `https://`.
- Certificates and profiles for signing are only in the keychain or the secret store of the CI.

**React Native, Flutter, Kotlin Multiplatform**

- Values in JavaScript (`EXPO_PUBLIC_`), in `--dart-define` or in common code are in the app too: the same prohibition applies.
- Native parts and common code receive the environment from the same place, so that they cannot differ.

Secrets that arise in the app, such as a login, are in the Keychain or Keystore (`coding/frameworks/android`, `coding/frameworks/react-native`).

## CI

- Secrets are stored separately for each environment, and only the job that needs them receives them. Production needs an approval.
- Files such as `keystore.properties` are created during the run with narrow rights, and deleted at the end, also after a failure. They are never in artifacts, caches or logs.
- Code from outside contributors runs without secrets (`main/build-logic`, *Continuous integration*).

## If a secret was in a file, app or git

Replace it at the provider **first** (`main/security`, *Secrets*). A new version of the app or deleting the file does not help, because old versions and the git history remain.
