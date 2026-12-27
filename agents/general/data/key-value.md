# Key-Value

- For caches, sessions, locks, counters and queues. State for each whether losing it is acceptable.
- Every key follows a documented pattern, for example `app:area:id`. Every cache entry has an expiry time.
- Say what makes a cache entry invalid. The system must work, perhaps more slowly, with an empty cache.
- Never share a cached personal response between users.

## Redis

- Set `maxmemory` and an eviction policy that fits the use. Do not mix cache and data that must survive in one instance.
- `SCAN` instead of `KEYS`. Several connected steps in a transaction or a script.
- Locks have an expiry time and an owner, and only the owner releases them. They are no guarantee for correct data: `data/transactions`.
- Never reachable from the internet; login and limited rights are on.
- Check the licence of the chosen version (`legal/licenses`); Redis changed it several times, and Valkey is a compatible alternative.
