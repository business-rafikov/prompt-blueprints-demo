# Key-Value

## General rules

- For caches, sessions, locks, counters and queues. State for each whether losing it is acceptable. The main database stays the truth.
- Every key follows a documented pattern, for example `app:area:id`. Every cache entry has an expiry time.
- Say what makes a cache entry invalid. The system must work, perhaps more slowly, with an empty cache.
- Never share a cached personal response between users. No personal data in the name of a key (`security/data-protection`).

### Choice

| Product | Licence | Use |
|---|---|---|
| **Valkey** | BSD-3-Clause, under the Linux Foundation | **First choice** for new projects |
| **Redis** up to 7.2 | BSD-3-Clause | Outdated: move to Valkey |
| **Redis** 7.4 and later | RSALv2 or SSPLv1; from version 8 also AGPLv3 | Conflicts with `business/legal`, *Licenses*: only with the user's approval |
| Service of a cloud | Contract with the provider | Allowed; prefer the variant with Valkey |

For a small project, first check whether a table in the main database or a cache inside the process is sufficient.

## Valkey

Continuation of Redis 7.2.4 by its community. **MUST:** follow the [documentation](https://valkey.io/topics/) of the installed version.

### Version and compatibility

- Use the latest stable minor version, and install security corrections at once. State in December 2026: 9.2. Each minor version is maintained for three years, the last one of each main version receives security corrections for five ([releases](https://valkey.io/topics/releases/)).
- Protocol, commands, configuration and data files are compatible with **Redis up to 7.2.** Clients for Redis work without changes in the code. The compatibility ends there: **data files of Redis 7.4 and later cannot be read,** and newer commands of the two differ. Do not copy examples for Redis 8.
- `INFO` reports `redis_version:7.2.4` for old clients. The real version is in `valkey_version`.
- **Client library:** a maintained one that names Valkey as supported: Valkey GLIDE (official, for several languages), `valkey-py`, or the established library of the framework. One per project.
- Search, JSON and Bloom filters are separate modules (`valkey-search`, `valkey-json`, `valkey-bloom`). Check that the chosen package or cloud service contains them. Modules of Redis Ltd. have other licences.

### Suitable data types

| Purpose | Type | Remember |
|---|---|---|
| Cache of single values | String with `EX` | Write value and expiry in **one** command: `SET key value EX 300` |
| Object with fields, session | Hash | Single fields can expire on their own since 9.0 (`HSETEX`, `HEXPIRE`) |
| Counter, limit for requests | String with `INCR` | Set the expiry in the same script or transaction, otherwise the counter can stay forever |
| Ranking, sorting by time | Sorted set | Remove old entries, or it grows without limit |
| Tasks, events | **Stream** with groups | Limit the length (`MAXLEN`), confirm after processing (`XACK`), take over abandoned messages (`XAUTOCLAIM`); processing twice must be harmless |
| Short notice to connected programs | Pub/Sub | Who is not connected at that moment never receives it: not for tasks |
| Counting different values roughly | HyperLogLog | An estimate, not for invoices |

- A queue on which money or orders depend needs persistence and a comparison with the main database, or a real message system (`data/messaging`).
- Avoid very large keys: from about 1 MB for a value or 10 000 elements, divide them. Delete with `UNLINK`, not `DEL`, where the version does not already do this in the background.

### Memory

- **MUST:** set `maxmemory`. Without it, Valkey takes memory until the operating system ends it. Leave a reserve for snapshots, replication and clients: starting value 60 to 70 % of the memory of the container or server.
- **The default `noeviction` refuses writing when the memory is full.** Choose deliberately:

| Use | `maxmemory-policy` |
|---|---|
| Pure cache | `allkeys-lfu` or `allkeys-lru` |
| Queue, session, lock: nothing may disappear | `noeviction`, with an alarm at 80 % |

- **Do not mix the two in one instance:** the policy applies to the whole instance, not to a numbered database.
- Give many entries slightly different expiry times (for example ± 10 %), so that they do not all disappear at once. When an entry is missing, only one process recalculates it, the others wait or use the old value.

### Commands and connections

- Commands run one after the other: one slow command stops everybody. **NEVER** use `KEYS`, `FLUSHALL` or `FLUSHDB` in application code; `SCAN` instead of `KEYS`; no complete reading of large keys (`HGETALL`, `SMEMBERS`, `LRANGE 0 -1`).
- One pool of connections per process, with a time limit for connecting and answering. If Valkey does not answer, the application continues with the main database, but with a limit, so that it is not overloaded.
- Many commands at once: pipeline in portions of 100 to 1000. Steps that belong together: `MULTI`/`EXEC` or a script. There is **no rollback:** commands before and after a failed one are carried out.
- Scripts are short and part of the code. Values are passed as `KEYS` and `ARGV`, **NEVER** joined into the text of the script.
- Foreign input is never the complete name of a key; check its form and length.

### Locks

- Take: `SET lock:<name> <random value> NX PX 30000`. Release only the own lock: `DELIFEQ lock:<name> <random value>` (since 9.0), before that with a script that compares and deletes.
- Replication is asynchronous: after a failover two owners are possible. A lock saves double work but is no guarantee for correct data: `data/transactions`.

### Persistence and failure

| Use | Setting |
|---|---|
| Pure cache | No persistence (`save ""`, `appendonly no`) |
| Sessions, queues | `appendonly yes` with `appendfsync everysec`: at most about one or two seconds are lost |
| Nothing may be lost | Belongs in the main database |

- Snapshots (RDB) are for backups. While one is written, much additional memory can be needed. Since 9.2 this can be avoided with a background thread instead of a second process (`forkless-policy prefer-forkless`, needs `forkless-infrastructure-enabled yes` at the start): new, therefore test it first.
- **Failure:** a replica with **three** Sentinels on separate machines, or a cluster. A replica is no backup: a wrong deletion is copied at once.
- `min-replicas-to-write` limits lost data when the connection between servers breaks. `WAIT` reduces the risk for single writes but does not remove it.
- **Cluster** only if one server is not sufficient in memory or speed. Commands with several keys work only in the same slot: keys that belong together share a part in braces, `{user:42}:cart`. One very popular key cannot be divided by a cluster.

### Security

- **Made for trusted clients in a closed network** ([security](https://valkey.io/topics/security/)). **NEVER** reachable from the internet: bind to the internal address, `protected-mode yes`, firewall or private subnet.
- **ACL:** a user of its own for each application with a long password, only its key pattern and command groups; the user `default` is switched off. Since 9.1, rights can be limited to numbered databases (`db=`), since 9.2 combined in roles.

  ```text
  user default off
  user shop on #<SHA-256 of the password> ~shop:* +@read +@write +@transaction +@connection -@dangerous
  ```

  Scripts (`+@scripting`) and Pub/Sub (`+@pubsub` with the channels, `&shop:*`) only if the application uses them.

- TLS for every connection that leaves the machine, also between replicas and in the cluster (`tls-replication yes`, `tls-cluster yes`), and port 0 for unencrypted ones. Certificates are reloaded automatically if `tls-auto-reload-interval` is set (since 9.1).
- `enable-debug-command`, `enable-module-command` and `enable-protected-configs` stay `no`. Administration has its own user.
- Runs without `root`, in the container with a read-only file system except for the data folder (`environment/containers`). Official image `valkey/valkey` with a fixed version.
- Password in the secret store (`security/security`), not in the command line. Data on the disk is not encrypted by Valkey: encrypt the volume. Snapshots contain everything and are protected like the main database.

### Observation

Alarms (`deployment/monitoring`) for:

- memory above 80 % of `maxmemory`, evicted keys although nothing may be evicted, share of hits falling;
- slow or large commands (`COMMANDLOG`, successor of `SLOWLOG`, since 8.1), latency, blocked or refused connections;
- replica far behind or missing, failed snapshot or writing of the AOF, change of the primary;
- number of keys without expiry, length of streams, messages not confirmed.

### Moving from Redis

1. Find out version and licence of the old server, modules and commands used.
2. **Up to 7.2:** make Valkey a replica of the old server, wait until it is equal, switch the applications, then make it the primary. Or take over the snapshot with a short interruption. Follow the [guide](https://valkey.io/topics/migration/).
3. **From 7.4:** files and replication are not usable. Let a cache fill itself anew; copy other data with a program, key by key including expiry, and compare the numbers.
4. Try it before with a copy, keep the old server until the agreed time, and plan the way back: files written by newer versions of Valkey cannot be read by Redis 7.2.

### Tests

- Integration tests run against a real Valkey of the production version in a container, not an imitation.
- Tested cases: Valkey is empty, not reachable, full, slow, and changes its primary.

## Redis

- The rules for Valkey apply, except for its version, licence, modules and commands since 7.2.4: for these, read the documentation of the installed version of Redis.
- `CONFIG` and new commands of Redis 8 are not used if a later move to Valkey is planned.
