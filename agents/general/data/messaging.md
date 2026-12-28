# Messaging

Queues and streams between programs: jobs in the background, events, transfer of data. Order of steps in the product: `workflow/workflow`. Effects on data: `data/transactions`.

## General rules

### Choice

| Need | Choice |
|---|---|
| Jobs of one application, moderate amount | **Table in the existing database** with `FOR UPDATE SKIP LOCKED`, or the queue of the framework. No new system, common transaction |
| Jobs with distribution by rules, priorities, delay, several programs | **RabbitMQ** |
| Stream of events that several programs read independently and again; very large amounts | **Kafka** |
| Very simple jobs with delay and priority, on one server, loss of the server acceptable | **Beanstalkd** |
| Everything already in one cloud | Its service (`deployment/cloud`), with the same rules |

- **Queue or stream:** in a queue a message disappears after processing; in a stream it stays for a period and every group of readers has its own position.
- A new system for messages is a decision of the user (`workflow/decisions`), because it must be operated, watched and secured.

### Message

- Fields: unique identifier, type, **version of the structure**, time of the event, source, `traceparent`, and the key that determines the order. A common format such as CloudEvents saves own inventions.
- The structure is described (JSON Schema, Avro, Protobuf), lies in version control and is checked by sender and receiver. Changes only add; receivers ignore unknown fields. A breaking change is a new type or topic.
- **Small:** identifiers instead of whole documents, large contents in `data/object-storage`. No secrets, and personal data only if unavoidable, because copies remain in logs and storage (`security/data-protection`).
- Name: event in the past (`order.paid`) or order to act (`invoice.create`), never mixed.

### Sending

- Database and message together only through the table for outgoing messages (*outbox*, `data/transactions`).
- **Wait for the confirmation of the server,** and handle its absence: repeat with the same identifier.
- A full or unreachable system must not stop the product: limit, waiting time, and stated behaviour.

### Receiving

- **At least once is the normal case.** Every receiver is idempotent (`data/transactions`, *Same request, one effect*). "Exactly once" of a product covers only its own storage, never an e-mail or a foreign system.
- **Confirm only after the work is stored,** never on receipt.
- Order is guaranteed only within one key or queue with one receiver, and is lost by repetition. If it matters: version in the message, older ones are ignored.
- Distinguish errors: **temporary** (repeat with growing, random pauses and a highest number) and **permanent** (wrong structure: put aside immediately).
- **Place for failed messages** (*dead letter*) for every queue, with reason, alarm, responsible person, a tested way to process them again, and a period of keeping. Without it, one bad message blocks everything or disappears.
- Limit the messages fetched in advance. Processing has a time limit shorter than that of the server.
- On shutdown: accept nothing new, finish the current work, confirm, close (`SIGTERM`).
- Content of messages is foreign input: check it, and **never** deserialize objects of the language from it (`security/security`).

### Operation

- Watch: **age of the oldest message,** length or delay, failed ones, repetitions, receivers, disk. The age says more than the length.
- Every queue has a limit for length or time and a stated behaviour when it is reached.
- Queues and topics are created by code or configuration in version control, not by accident by the first sender.
- Login, TLS, and rights per program only for its own queues; no administration page on the internet.
- Tests: message twice, wrong order, unknown version, stop of the receiver in the middle, server away.

## Kafka

- Apache-2.0. Since version 4 **without ZooKeeper** (KRaft only); older guides are wrong. The way from 3 leads through a version with KRaft.
- **Order only within a partition.** The key of the message chooses it (for example the customer). Choose the number of partitions with reserve: a later increase changes the assignment of keys and breaks the order.
- **Safety:** three copies, `min.insync.replicas=2`, `acks=all`, `enable.idempotence=true`; `unclean.leader.election.enable=false`.
- `auto.create.topics.enable=false`, because a typing error otherwise creates a topic with wrong settings.
- **Receiver:** `enable.auto.commit=false`, commit the position after the work. Work longer than `max.poll.interval.ms` leads to redistribution and double processing: fetch fewer messages. New receivers with `group.protocol=consumer`.
- A bad message blocks its partition: after a few attempts, write it into a topic of its own and continue.
- **Queues in Kafka** (*share groups*): ready for production since 4.2, use at least 4.2.1 because of a corrected deadlock. Without order; a topic for failed messages since 4.4. No part in transactions of Kafka: for those, ordinary groups.
- Transactions apply only from Kafka to Kafka, with `isolation.level=read_committed` for readers.
- **Keeping:** state `retention.ms` and `retention.bytes` for every topic. `cleanup.policy=compact` keeps the last value per key; deletion by a message without content. Deletion of a person: short period, or encryption with a key per person that is destroyed.
- **Security is off by default:** SASL or mTLS with TLS, `StandardAuthorizer`, `allow.everyone.if.no.acl.found=false`. Protect Connect and Schema Registry too: connectors can read files and reach other systems. Check licences of additional parts: some are not open source (Confluent Community Licence).
- Watch the delay per group (*consumer lag*), partitions with too few copies, disk.

## RabbitMQ

- MPL-2.0. Community support exists only for the **newest minor series:** plan an update every few months, one series after the other according to the upgrade table.
- **Important queues are *quorum queues*** on three or five nodes. Mirrored classic queues were removed in version 4.0, and guides with `ha-mode` are out of date. *Streams* for reading several times. *Classic* only for short-lived data.
- Sending: *publisher confirms* and `mandatory`, so that a message without a matching queue does not disappear silently. Durable queue **and** persistent message.
- Receiving: confirm by hand, `prefetch` from about 10 to 100, tried by measurement; never unlimited.
- **Repetition:** quorum queues have a limit of 20 by default. Since 4.3 only failed attempts count: `basic.nack` with requeue is no longer counted and can run endlessly. Use `basic.reject`, and always configure a *dead letter exchange*.
- For failed messages that must not be lost: `dead-letter-strategy=at-least-once` together with `overflow=reject-publish`.
- Delay: since 4.4 built into quorum queues (`x-opt-delivery-time`); before that through a queue with an expiry, instead of the plugin that is no longer needed.
- Queues that are neither durable nor exclusive are refused by default since 4.3.
- One long connection per process and one channel per thread; do not open a connection per message.
- **Security:** delete `guest`, one account and *virtual host* per application, no anonymous login, TLS, ports 5672, 15672 and 25672 only internally, the Erlang cookie is a secret.
- Limits: `disk_free_limit` at least several GB (the default of 50 MB is too small), limits for memory and queue length. At the limit the server blocks **all senders**: alarm before it.

## Beanstalkd

- MIT, small and fast, slow development. **One server without copies, login, encryption or rights.** Not for money, orders or personal data; for new projects first consider the table in the database.
- **Listens on all addresses by default** (`0.0.0.0:11300`): always `-l 127.0.0.1` or a socket file, plus a firewall. Whoever reaches the port can read and delete everything.
- Without `-b <folder>` everything is lost at a restart. With it, up to 50 ms are lost after a power failure (`-f 0` writes at once and is slower).
- One *tube* per kind of job, never `default`. The receiver ignores `default`.
- **`TTR` is the time for processing.** When it has run out, a second worker receives the same job while the first is still working, and the first cannot delete it any more (`NOT_FOUND`). Choose it longer than the longest work, use `touch` for long work, and stay idempotent.
- After success `delete`; temporary error `release` **with a delay;** permanent error `bury`. There is no highest number of attempts: check `releases` and `timeouts` with `stats-job` in the program.
- **Buried jobs stay forever** until somebody takes care: alarm on `current-jobs-buried`.
- A job is at most 65,535 bytes: store only an identifier.
- High priority is a small number. Constantly arriving urgent jobs let the others wait forever: separate tube.
