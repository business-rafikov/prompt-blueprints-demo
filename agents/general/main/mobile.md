# Mobile

Rules for mobile apps (Android, iOS, React Native, Flutter, Kotlin Multiplatform). Other topics with rules for apps:

| Subject | Topic |
|---|---|
| Environments, identifiers, values and keys in the app | `environment/environment`, *Mobile apps* |
| Security (OWASP MASVS) | `qa/standards`, *Security checklists*; `security/security` |
| Code | `coding/frameworks/android`, `coding/frameworks/react-native`, for other languages `coding/general-rules` |
| Interface, accessibility, speed | `main/ui`, `main/accessibility`, `main/performance` |
| Audio, video, pictures | `business/legal`, *Media formats* |
| Texts in many languages | `main/i18n-l10n`, `features/nlp` |

## Demo profile

**MUST:** every app that stores data on the device has two profiles, and the user can switch between them in the interface:

- **Normal profile:** the real data.
- **Demo profile:** invented data with which **every function can be examined in detail**, without login, preparation or danger for real data.

### Separate storage with the suffix `_demo`

**MUST:** each storage of the app exists twice. The one of the demo profile has the same name with the suffix `_demo`, before the file extension:

| Storage | Normal | Demo |
|---|---|---|
| Database (Room, SQLite, Core Data) | `app.db` | `app_demo.db` |
| Folder for files, pictures, documents | `files/` | `files_demo/` |
| Settings (DataStore, UserDefaults, SharedPreferences) | `settings` | `settings_demo` |
| Entries in Keychain or Keystore | `session` | `session_demo` |
| Cache, temporary files | `cache/images/` | `cache/images_demo/` |
| Search index, vectors, models of the user | `search_index` | `search_index_demo` |
| Shared containers for widgets and extensions | `shared.db` | `shared_demo.db` |
| Names of background jobs and notifications | `sync` | `sync_demo` |

- **Structure is copied, content is not.** Both profiles have the same schema, the same code and the same migrations. **NEVER** copy real data into the demo profile, or demo data into the normal one.
- **One place creates all names,** for example a class `StorageProfile` with the suffix `""` or `"_demo"`. All other code receives the opened storage and does not know the profile. No `if (demo)` in screens and business rules.
- The only storage without a pair is the choice of the profile itself (`active_profile`).
- A new storage gets its demo counterpart in the same task. An automatic check searches for names of storages outside the one place.
- Demo storage is excluded from the backup of the device and from synchronization.

### Switching

- In the settings, reachable in at most three steps, and on the login screen if the app has one. The user confirms, and the app shows the start screen of the other profile.
- **MUST: when the user chooses the demo profile, the app asks which language of the demo content to import** (*Choosing the language*).
- **Complete change:** stop running jobs and connections, close the storages, discard everything in memory (view models, caches, session), then build up again with the other suffix. Nothing of the old profile remains visible, also not in notifications, widgets, or the preview of recent apps.
- **The demo profile is always recognizable:** a permanent mark on every screen, not only a colour (`main/ui`). It also appears in exported files and shared content.
- After a restart, the last profile is active again. The normal one is the default after installation.
- Returning to the normal profile asks for the same protection as usual (PIN, biometrics, login). The demo profile never opens a way to real data.

### Content

- From `data/synthetic-datasets`: invented, with a fixed seed, delivered with the app or generated at the first switch, in all languages of *Languages of the demo content*.
- **Complete:** a list in the project file connects each function and each important state with a demo record: empty, normal, very many, very long, error, expired, without rights, offline, every role and every paid level.
- Dates are relative to today, so that "yesterday" and "next week" remain true.
- **Everything may be changed and deleted.** "Reset demo data" restores the initial state and deletes only storage with `_demo`. The code refuses to delete a storage without the suffix here.
- A new or changed function includes its demo data in the same task.

### Languages of the demo content

**MUST:** the demo content is generated in **all** of these languages, also if the interface of the app is offered in fewer:

| Language | Tag | Direction | Watch out for |
|---|---|---|---|
| English | `en` | Left to right | Source for comparing completeness |
| French | `fr` | Left to right | Long texts; narrow space before `:`, `;`, `!` and `?` |
| Spanish | `es` | Left to right | `¿` and `¡`; two family names |
| Portuguese (Brazil) | `pt-BR` | Left to right | Not the wording of Portugal |
| Russian | `ru` | Left to right | Cyrillic; several plural forms and cases; long words |
| Chinese | `zh-Hans` | Left to right | Simplified script; no spaces; family name first |
| Hindi | `hi` | Left to right | Devanagari with joined characters; groups of digits such as `12,34,567` |
| Tamil | `ta` | Left to right | Very long words; tall characters |
| Indonesian | `id` | Left to right | Many people have only one name. Older parts of Android use the tag `in` |
| Arabic | `ar` | **Right to left** | Joined letters; six plural forms; numbers and Latin names within the text |
| Persian | `fa` | **Right to left** | Own letters and digits; zero-width non-joiner; Solar Hijri calendar |
| Amharic | `am` | Left to right | Ethiopic script needs a font; own calendar; name of the father instead of a family name |
| Turkish | `tr` | Left to right | `i`/`İ` and `ı`/`I` when changing upper and lower case; long words |
| Urdu | `ur` | **Right to left** | Nastaliq style needs much more line height |
| Thai | `th` | Left to right | No spaces between words; marks above and below; Buddhist calendar |
| Vietnamese | `vi` | Left to right | Two marks on one letter; family name first |
| Swahili | `sw` | Left to right | Long words; plural by prefix |
| Lingala | `ln` | Left to right | Letters `ɛ` and `ɔ`, tone marks; little support by libraries |
| Malagasy | `mg` | Left to right | Very long names and words; little support by libraries |
| Japanese | `ja` | Left to right | Three scripts mixed; no spaces; family name first, with its reading |

- **Everything a user reads is included:** names, titles, descriptions, messages, comments, categories, search examples, prepared answers of AI, text in pictures and documents, subtitles.
- **Written for the language, not translated word by word:** names of people and places, addresses, currency, units, food, holidays and everyday situations fit a region where it is spoken. All values stay invented (`data/synthetic-datasets`).
- **The same basis for all:** each record has the same identifier, amounts, relative dates and states in every language, so that each function and state can be examined in each language. Only texts and regional details differ. Numbers and dates come from code.
- Some records mix languages on purpose: Latin names in Arabic text, English terms in Japanese, emoji.
- **Quality:** texts from a model are marked as unchecked until a native speaker has read them (`main/i18n-l10n`, *Localization*). Lingala, Malagasy and Amharic are checked first, because models make more mistakes there. No text goes into pictures for the store unchecked.
- **Size:** texts are stored for each language separately. If all together exceed the limit in the project file, English and the language of the device are delivered with the app, and the others are loaded when chosen; the choice then shows the size.
- Fonts: if the device has none for a script, the app brings a permitted one (`business/legal`, *Licenses*).
- **An automatic check** compares all languages with English: same records and fields, nothing empty, nothing left in English by mistake, correct script, placeholders complete.
- Fewer or other languages only by the user's decision, recorded in `workflow/overrides`.

#### Choosing the language

- **The list appears when the demo profile is chosen,** before the import. It contains all languages above, each with its own name and the name in the language of the app ("العربية – Arabic"), with a search field, no flags.
- The language of the app is selected in advance, otherwise English, so that one tap is enough. The user can also cancel and stays in the normal profile.
- **Only the chosen language is imported** into the storage with `_demo`, with visible progress. The import is complete or has no effect: after an interruption or without a network, the app says so and offers a language that is already on the device.
- **The interface keeps its language.** If the app is also offered in the chosen one, it asks whether the interface should change too, only for the demo profile.
- On later visits the app opens the demo profile with the language imported last, without asking again. **"Change language of demo data"** stands in the settings and at the permanent mark of the demo profile.
- Another language replaces the prepared records. If the user has created or changed something in the demo profile, the app asks first: keep these records or start afresh.
- "Reset demo data" restores the initial state in the present language.

### Effects outside the app

- The demo profile sends **nothing** to production: no real payments, messages, orders, invitations, analyses of use, or synchronization. In place of the server there is an imitation in the app, or a separate demo server with the same interface.
- Paid functions are open in the demo profile, but only with demo data.
- Functions of the device (camera, location, contacts) work with prepared examples, if the user does not allow access.
- Answers of AI are prepared or limited by a small budget (`main/ai`, *Costs and limits*) and marked as examples.

### In the published app

- **MUST:** the demo profile is part of the published version, with all its functions: for customers before registration, for training, for pictures in the store, and for the examiners of the stores.
- It is not an environment: development, testing and production (`environment/environment`) are separate apps, and each has both profiles.
- The demo data does not enlarge the app beyond the size stated in the project file.

### Tests

- Fill both profiles, switch several times, also during a running synchronization: no record, file, setting or notification appears in the wrong profile.
- "Reset demo data" and removing the demo profile leave the normal profile byte for byte unchanged.
- An update of the app migrates both databases, also the one that is not active.
- In the demo profile, the test records all connections: none goes to production.
- Automatic tests of the interface run through every function in the demo profile (`qa/qa`).
- Choosing the language: import of each one, cancelling, interruption, no network, change with own records, restart. The normal profile remains unchanged each time.
- **In every language of the demo content:** pictures of the most important screens, searched for cut-off text, empty squares instead of characters, wrong direction and wrong line breaks. At least Arabic, Urdu, Thai, Tamil, Amharic and Japanese are also looked at by a person.
