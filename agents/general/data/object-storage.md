# Object storage

Files and other large contents (pictures, documents, videos, backups, exports) under a key, reached through HTTP, usually with the interface of Amazon S3. Contents and formats: `data/files`. Accounts and regions: `deployment/cloud`.

## General rules

### Structure

- **The database holds the truth about the file:** identifier, owner, original name, type, size, checksum, state, time, period. The storage holds only the content. Never search or decide about rights by listing the storage.
- **Keys** are created by the server and cannot be guessed: `<area>/<customer>/<uuid>`. No names of people, e-mail addresses or original file names in the key, because keys appear in logs and addresses.
- Contents are **not changed** but stored under a new key, so that caches, backups and running downloads stay correct.
- There are no folders and no renaming: `/` is a part of the name, and "moving" is copying and deleting.
- Separate buckets for public files, private files, uploads that were not checked, backups and logs, because rights, periods and encryption differ. One set per environment.

### Uploading and downloading

- **Large files go directly** between user and storage with a signed address (*presigned URL*) that the server creates **after checking the right**: valid for minutes, for one key and one method. It works for everybody who knows it: do not log it.
- Uploads: limit size and type **in the signature** (POST policy or signed headers), because the browser can claim anything.
- **States:** requested → uploaded → checked → available. Files arrive in a separate area; only after checking real type, size, malware and pictures (`security/security`, *Input*) do they get into the final one.
- Large files in parts (*multipart*), which can continue after an interruption. Verify with a checksum.
- Foreign files are delivered from a **separate domain** with `Content-Disposition: attachment`, the stored type and `X-Content-Type-Options: nosniff`, because HTML and SVG would otherwise run as part of our page.
- Public files through a distribution network with long caching, because their key changes with the content.

### File and database stay equal

- There is no common transaction. Order: write the record "requested", upload, check, set to "available". When deleting: mark the record, delete the object, then the record.
- A daily comparison finds objects without a record and records without an object. Objects without a record are deleted only after a waiting time.
- Events of the storage arrive at least once and sometimes late or in a different order: process them repeatably (`data/messaging`).

### Protection and costs

- **NEVER** public by default. Public access is blocked for the whole account, and exceptions are in the project file.
- Rights by role and only for the needed prefix and action; the application has no right to change rules of the bucket.
- Encryption at rest and TLS only. Versions for important data, so that overwriting and deleting can be undone; an unchangeable copy (*object lock*) for backups.
- **Rules for the period** (*lifecycle*): delete expired files, **interrupted multipart uploads** (they cost money unseen), and old versions. Deleting by law must include versions and copies: `security/data-protection`.
- Costs arise from requests, outgoing data and early deletion in cheap classes, not only from the amount: state them before choosing a class. Many small files are combined.
- Cross-origin rules (CORS) name exact origins and methods, never `*` with writing.

## Amazon S3

- *Block Public Access* for the account, *Bucket owner enforced* (no ACL), policy that refuses access without TLS.
- Reading after writing is consistent. Two writers at the same key: the last one wins; prevent this with conditional writing (`If-None-Match: *`, `If-Match`).
- Private access from the own network through a gateway endpoint, also against costs of the NAT gateway.
- `ETag` is not always the MD5 of the content: use the checksum fields (SHA-256, CRC).
- Distribution through CloudFront with *Origin Access Control*, the bucket stays private.

## Other clouds

| Provider | Remember |
|---|---|
| **Google Cloud Storage** | *Uniform bucket-level access*, *Public access prevention*; interface of S3 only partly compatible |
| **Azure Blob Storage** | Own interface, not S3. *User delegation SAS* instead of the account key; switch off access by the shared key |
| **Cloudflare R2, other providers with S3 interface** | Test each function used (versions, lock, conditions, events): "S3-compatible" rarely means complete |

## Own server

- **MinIO is no longer maintained as open source** (repository closed in 2026) and was AGPL: not for new projects; plan the move for existing ones, because security corrections are missing.

| Product | Licence | Suitable for |
|---|---|---|
| **SeaweedFS** | Apache-2.0 | Many small files, one to several servers |
| **RustFS** | Apache-2.0 | Similar to MinIO; still young: test thoroughly |
| **Ceph** (RADOS Gateway) | LGPL | Large installations with own staff |
| **Garage** | AGPL-3.0 | Small, distributed installations; only with approval (`business/legal`, *Licenses*) |

- For one server without the need for this interface, a folder outside the web root is sufficient, behind an own class with the same functions, so that a change remains possible.
- The administration page and the interface are not reachable from the internet; standard passwords are changed before the first start.
- Copies on several disks are no backup. Tests run against the same product as production.
