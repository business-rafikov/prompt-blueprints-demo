# Key-Value

- **Product and version, licence:** <Valkey 9.2, BSD-3-Clause>
- **Client library:** <name, version>
- **Modules:** <none, or name and licence>

## Instances

| Instance | Use | Memory limit, eviction | Persistence | Failure | Users and rights |
|---|---|---|---|---|---|
| <name> | <cache or data that must survive> | <value, policy> | <none, AOF, snapshots> | <single, replica with Sentinel, cluster> | <user, key pattern, commands> |

## Keys

| Key pattern | Type | Content | Expires after | Becomes invalid when | Loss acceptable |
|---|---|---|---|---|---|
| `<app:area:id>` | <type> | <content> | <time> | <event> | <yes/no> |

- **Behaviour when the server does not answer:** <what the application does>
