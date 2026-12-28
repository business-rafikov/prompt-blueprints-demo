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

Separate copies for reading, or data only in memory, are possible if the user accepts the consequences in writing (`workflow/decisions`). Relaxed isolation: next section.

### Relaxing the isolation

A lower isolation level gives more speed under heavy load, because transactions wait less, stop each other less often and hold old states for a shorter time. The database then no longer prevents certain errors, and **the code must do it.** Lowering the level is therefore a change of the code, never only of a setting.

**When it is permitted**

- A measurement under realistic load shows that waiting for locks, deadlocks or repeated transactions are the limit. First exhaust what costs no correctness: shorter transactions, missing indexes, no network calls inside, constant order of locks, smaller groups, one statement instead of read and write.
- **Per transaction, not for the whole system.** Name each operation in the project file with its level, the errors that become possible, the protection in the code, and the test. The user confirms it (`workflow/decisions`).
- **NEVER** relax for money, stock, bookings, rights or unique numbers without one of the protections below. **NEVER** use `READ UNCOMMITTED` for anything that is stored, decided or shown as fact, because it reads changes that are later undone.

**What becomes possible** (names of the SQL standard; how the products differ from it: sections of the databases)

| Error | Example | Possible from this level downwards |
|---|---|---|
| **Write skew:** two transactions read the same, change different rows and together break a rule | Two doctors go off duty at the same time, each sees the other one still there | `REPEATABLE READ` |
| **Phantom:** the same search finds new rows | Two bookings for the same room, both found it free | `REPEATABLE READ` in the standard; often `READ COMMITTED` |
| **Lost change:** both read 100, calculate, and write their result | One of two deductions disappears | `READ COMMITTED`, in some products `REPEATABLE READ` |
| **Changed reading:** the same row has another value the second time | Sum and single items of a report do not fit | `READ COMMITTED` |
| **Dirty reading:** a value that is never confirmed | Shipping starts for a payment that is undone | `READ UNCOMMITTED` |

**How the code must be rewritten**

| Code that relied on the higher level | After relaxing |
|---|---|
| Read, calculate in the program, write the result | One statement with calculation and condition, then **check the number of changed rows**; or a version number in `WHERE` |
| Read, check, then change the same row | `SELECT … FOR UPDATE` before the check; check only what was read **after** getting the lock |
| "Does it exist? If not, insert" | Unique index and `INSERT … ON CONFLICT` or `ON DUPLICATE KEY`; the violation is a normal case with its own answer |
| Rule over several rows (sum, at least one, no overlap) | Constraint of the database where one fits; otherwise lock or change **one common row** (the account, the room, the shift) in every operation concerned; or keep this one operation at `SERIALIZABLE` |
| Several queries that must fit together (report, export) | One single query; or a read-only transaction with a fixed state (`REPEATABLE READ`), if possible on a copy for reading |
| Reading in pages or groups while others change | Continue by key instead of `OFFSET`; a fixed upper limit; repeated processing does no harm |
| Value read earlier in the transaction and used later | Read again under the lock, or pass the version along |
| Decision based on a copy for reading or a cache | Only for display; the change checks again in the main database |

**Consequences to plan**

- **All code that writes the same data** must follow the same protection: other services, jobs, administration, imports, manual SQL. One forgotten place is sufficient for wrong data. Therefore put the operation in one place, and rules into the database where possible.
- Errors change their form: before, the database reported a conflict; now nothing is reported, or zero rows are changed. **An unchecked "0 rows" is a lost operation.**
- Set the level **at the start of each transaction** in the code, not on the connection, because connections from a pool carry it to the next user. An ORM needs its own setting: check the SQL that is really sent.
- `SERIALIZABLE` protects only among transactions that all use it. A single relaxed one that writes the same data breaks the protection for all.
- Libraries and stored procedures may rely on a level: search for them before changing it.

**Procedure:** measure → list the operations and their invariants → rewrite the code while the **old level is still active** → tests with simultaneous transactions that fail without the protection → lower the level for one operation, behind a switch → watch the check of the invariants, conflicts and speed → next one. If the gain is small, return to the higher level.

Lower **safety of storing** is another decision: confirming before the data is on the disk loses the last changes after a crash. Only for data that may be lost, per transaction.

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

- For each relaxed operation: the two transactions in the harmful order, controlled step by step, at the level and with the product and version of production.
- Two and more simultaneous changes of the same record against the real database, a repeated request, an interruption after every step, events twice and in the wrong order.

## PostgreSQL

- [Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html). Default isolation: *Read Committed*.
- `READ UNCOMMITTED` behaves like `READ COMMITTED`: no dirty reading, and no gain.
- **`READ COMMITTED`:** every statement sees a new state. After waiting for a lock, `UPDATE` checks its condition again with the new row, therefore the statement with a condition is safe, but read-calculate-write loses changes.
- **`REPEATABLE READ`** is a fixed state for the whole transaction. Lost changes and phantoms are prevented, the former with error `40001`; **write skew remains possible.** Leaving this level therefore removes a protection that the code may not know of.
- **`SERIALIZABLE`** hardly blocks, but stops transactions with `40001`: repetition is mandatory. For long reports `READ ONLY DEFERRABLE`.
- Long transactions with a fixed state hinder `VACUUM`: keep them short.
- Safety of storing per transaction: `SET LOCAL synchronous_commit = off`; the last moments can be lost, but the data stays consistent.
- Repeat the transaction after `40P01` (deadlock) and `40001` (failed serialization).
- Limits: `lock_timeout`, `statement_timeout`, `idle_in_transaction_session_timeout`.

## MySQL/MariaDB

- [InnoDB Locking](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-transaction-model.html). Default isolation: *Repeatable Read*. Only InnoDB has transactions.
- **`REPEATABLE READ` in MySQL does not prevent lost changes:** plain reading sees the old state, while `UPDATE` and `SELECT … FOR UPDATE` see the newest one. Two different states in one transaction are possible, without an error. Read-calculate-write is wrong here even without relaxing.
- **MariaDB** with `innodb_snapshot_isolation = ON` (default in new versions, about from 11.6; check the own one) reports error 1020 instead: repeat the transaction. Do not switch it off as a "correction".
- **`READ COMMITTED`** avoids most locks on gaps between keys and thus many deadlocks and much waiting when inserting: the usual step for high load. Consequence: `SELECT … FOR UPDATE` over a range no longer prevents new rows in it; use a unique index or a common row. The binary log must be in the format `ROW`.
- **`SERIALIZABLE`** turns plain reading into locking reading: much waiting and deadlocks (1213), therefore only for single operations.
- `SET TRANSACTION ISOLATION LEVEL …` without `SESSION` applies only to the next transaction: use this form.
- Safety of storing: `innodb_flush_log_at_trx_commit = 1` and `sync_binlog = 1`; other values apply to the whole server, so not on one with important data.
- Repeat the transaction after error 1213 (deadlock). After error 1205 (waiting time for a lock) only the statement is rolled back by default: roll back the transaction yourself first.
- Limits: `innodb_lock_wait_timeout`, `max_execution_time` in MySQL or `max_statement_time` in MariaDB.

## Valkey and Redis

- Locks there reduce double work but do not guarantee correctness: they can expire during a pause or be lost when the server changes. The main database therefore still checks (version number or fencing token). How to take and release them: `data/key-value`, *Locks*.
- `MULTI`/`EXEC` has no rollback, therefore no money or bookings only there.
