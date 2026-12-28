# Kotlin libraries

The rules for all of them: `coding/general-rules`, *Frameworks and libraries*. An entry is not a permission: each new library needs approval.

| Name | Used for | Standard to keep |
|---|---|---|
| Room, DataStore, WorkManager | Storage, background work | Official guides; Room: exported schemas and tested migrations |
| Koin | Dependencies | Official guide; on Android either Koin or Hilt (`coding/frameworks/android`) |
| Coroutines, Flow, kotlinx.serialization, kotlinx-datetime | Base | `coding/kotlin`, *Coroutines*; before libraries of Java for the same purpose |
| Retrofit, OkHttp, Coil | Network, pictures | One reused client with time limits |
| Exposed, jOOQ, Hibernate | Database on the server | Documentation of the library; Hibernate: no lazy loading outside the transaction |
| JUnit, Kotest, MockK, Turbine | Tests | Official guide; time and dispatchers controlled by `kotlinx-coroutines-test` |
