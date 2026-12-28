# Transactions

How data stays correct when many changes happen at the same time: payments, bookings, stock, balances. Read together with the documentation of the exact database.

## General rules

### Decide first

- For every kind of data, the project file says whether it must be correct **at once** or may be correct **after a delay**, how long the delay may be, and what the user sees meanwhile.
- Write down the rules that must always be true (invariants), for example "the balance is never negative". The database enforces them where possible (`CHECK`, `UNIQUE`, foreign keys), and a regular check counts violations.
- Overbooking or a negative balance is allowed only if the user decided it, with a limit and a described solution.

### Same request, one effect

- **MUST:** every operation with a lasting effect that can arrive twice (payment, order, message, webhook, background job) has an **idempotency key**.
- The client creates the key once per intention (UUID) and sends the same one when repeating, in the header `Idempotency-Key`.
- The server stores the key with a fingerprint of the request and the result, with a unique index:
  - **Only our database changes:** key, change and result are in **one transaction**.
  - **A foreign system is called:** first save the key with the state "running", then call it with the same key, then save the result. A process that stopped in between is clarified by asking the foreign system.
- A store in memory may speed this up but is not the only protection, because it can lose data.
- Answers: same key and same request → the stored result, not an error; still running → `409`; same key with other content → `422`; key missing where required → `400`. The header is still an IETF draft: check its state.
- Keys belong to one user and one operation and have a documented lifetime, longer than any repetition.
- Consumers of events store the processed identifiers with a unique index, because events can arrive twice and in a different order.

### Order of choice

Use the first that is sufficient, and measure before going further.

1. **One statement** that checks and changes: `UPDATE account SET balance = balance - :x WHERE id = :id AND balance >= :x`, then check the number of changed rows.
2. **Version number** (optimistic): change only if the version is still the one that was read. Good if conflicts are rare.
3. **Lock on the row** (`SELECT … FOR UPDATE`): good if conflicts are frequent. `SKIP LOCKED` for queues.
4. **Stricter isolation** (`SERIALIZABLE`) for rules over several rows, with repetition.
5. **One writer per key:** changes for one account or product go through an ordered queue.
6. **Entries instead of a changed value:** store every movement and calculate the balance from them; combine many small changes into groups. Required for money: entries are never changed, only corrected by a new entry.

Relaxed isolation, separate copies for reading, or data only in memory are possible if the user accepts the consequences in writing (`decisions`).

### Locks and conflicts

- Lock always in the same order over all tables and rows, for example by rising identifier.
- Expect conflicts: a deadlock and a failed serialization mean **repeating the whole transaction** including its reads, 3 to 5 times with growing, random pauses. Other errors are not repeated blindly. Error codes: sections of the databases.
- Set limits: waiting time for locks, duration of statements, duration of idle transactions.
- The default isolation differs between databases. State the used one in the project file.
- A trigger or cascade that changes other tables is documented, because it is easily overlooked.

### Over several systems

- **No call over the network inside a transaction.** Save the intention, commit, call, save the result.
- Database and message queue are never changed one after the other without protection: write the event into a table in the same transaction and send it from there (*transactional outbox*).
- A process over several services consists of steps with a counter-step each (*saga*). Every state is stored, including "result unknown", which is clarified by asking the other system, not by guessing.
- A daily comparison with the payment provider or partner finds differences; each difference causes an alarm.

### Money

- Amount and currency together, exact types (`coding/general-rules`), rounding rule written down.
- Separate, unchangeable log of every step. Undoing a process, also many at once, is a prepared function and not work by hand.

### Tests

- Two and more simultaneous changes of the same record against the real database, a repeated request, an interruption after every step, events twice and in the wrong order.

## PostgreSQL

- [Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html). Default isolation: *Read Committed*.
- Repeat the transaction after `40P01` (deadlock) and `40001` (failed serialization).
- Limits: `lock_timeout`, `statement_timeout`, `idle_in_transaction_session_timeout`.

## MySQL/MariaDB

- [InnoDB Locking](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-transaction-model.html). Default isolation: *Repeatable Read*. Only InnoDB has transactions.
- Repeat the transaction after error 1213 (deadlock). After error 1205 (waiting time for a lock) only the statement is rolled back by default: roll back the transaction yourself first.
- Limits: `innodb_lock_wait_timeout`, `max_execution_time` in MySQL or `max_statement_time` in MariaDB.

## Valkey and Redis

- Locks there reduce double work but do not guarantee correctness: they can expire during a pause or be lost when the server changes. The main database therefore still checks (version number or fencing token). How to take and release them: `data/key-value`, *Locks*.
- `MULTI`/`EXEC` has no rollback, therefore no money or bookings only there.
