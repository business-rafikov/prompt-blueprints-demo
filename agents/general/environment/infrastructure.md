# Infrastructure

Rules for the network and the organization around the system: who can reach what, and who may do what. They follow the idea of *zero trust* (NIST SP 800-207): no connection is trusted because of its place. Single servers: `environment/operating-system`.

## Described in files

- Servers, networks, rights, DNS, alarms and backup rules are described in files in git (OpenTofu, Terraform, Ansible or the tool of the provider), checked like code and applied by a program. Changes by hand are found and undone.
- The state file of Terraform or OpenTofu can contain secrets in plain text: store it remotely, encrypted, with locking and few rights, **NEVER** in git. Commit the lock file of the providers.
- Before applying, the plan is read. A plan that deletes or replaces storage or databases needs the user's approval.
- The same files create a test environment. A complete new creation is tried regularly.

## Network

- **Zones:** public entry (reverse proxy, load balancer), application, data, administration, and development separately. Between zones only named connections are open; everything else is refused.
- Only the public entry has a public address. Databases, storage, queues, administration pages and container platforms are **NEVER** directly reachable from the internet, not even temporarily.
- Administration only through a VPN or an access service with a second factor, with personal accounts.
- Being in the internal network is not proof of permission: internal services check identity too, and connections between machines are encrypted.
- **Outgoing** connections are refused by default for servers and limited to named destinations. The internal information address of cloud providers (`169.254.169.254`), which can hand out access keys, is blocked for applications and containers that do not need it; where it is needed, only its protected version is permitted (IMDSv2 on AWS).
- The public entry limits size, time and number of requests. Protection against overload in layers: distribution network (CDN) or provider, public entry, application.
- Rules apply to IPv4 **and** IPv6. With IPv6 there is usually no address translation that hides a service by accident.
- An IP address is not an identity. It can be an additional condition, never the only one.
- Own services use ports above 1023, so that they need no `root` rights.
- Production, test and development share no networks, accounts, keys or databases.

## Encryption, domains and delivery

- TLS 1.3, with 1.2 for older clients, following RFC 9325 and the OWASP sheet on transport security; no older versions. HTTP/3 and HTTP/2 beside HTTP/1.1. Check from outside, for example with SSL Labs.
- **Certificates are renewed automatically** (ACME), with an alarm if this fails. The longest permitted validity of public certificates falls: 200 days since March 2026, 100 from March 2027, 47 from March 2029. Work by hand is no longer realistic.
- Internal connections use short-lived certificates of an own authority, separate for production and test.
- **Domains:** automatic renewal, lock against transfer, second factor, at least two people. CAA entries limit who may issue certificates; DNSSEC where the provider manages it reliably.
- DNS entries are deleted **before** the system they point to, because others could take over the address.
- **E-mail:** SPF, DKIM and DMARC, step by step up to `p=reject`. Domains that send nothing say so (`v=spf1 -all`, DMARC `p=reject`).
- **Distribution network and caches:** personal answers are never stored in shared caches (`Cache-Control: private` or `no-store`). Files with a fingerprint in the name: `public, max-age=31536000, immutable`. The origin accepts requests only from the distribution network.
- Load balancing takes health and load into account. Automatic scaling has an upper limit and an alarm for costs. Under overload, unimportant functions are switched off first.

## Accounts and organization

- Domain, DNS, hosting, repository, registries, app stores and e-mail belong to the owner's organization, not to a private account of a developer. At least two people can get access in an emergency.
- One person, one account, with a second factor that cannot be phished: passkey or hardware key. An authenticator app is the fallback, SMS and e-mail codes are not sufficient. Rights by role, as few as possible, reviewed at least every 6 months.
- People who leave lose access on the same day, and shared secrets they knew are replaced.
- Programs have accounts of their own with short-lived rights (OIDC) instead of permanent keys. Unavoidable keys are replaced regularly and automatically. Rights of CI: `deployment/ci-cd`, *Rights*.
- **SSH:** a small team uses personal keys (`ed25519`, better in hardware: `ed25519-sk`); a larger one uses certificates valid for hours, issued after login with a second factor.
- **Owner accounts** with complete rights are not used for daily work: two hardware keys in different places, every use causes an alarm, important systems need two people.
- Passwords and keys are never sent by messenger or e-mail, only through a password manager for teams.
- **Emergency access** to production exists and is tried: personal, approved by a second person where possible, limited in time, recorded completely. Afterwards the change is transferred into the files in git.
- An agent gets its own limited account. **NEVER** give it the personal administrator account or production rights without approval for the task.
- Changes of production are traceable: who, what, when, why. Important ones need a second person where the team is large enough.

## Supply chain

- Images and packages come through a registry of our own or a cache where possible, so that a foreign failure or deletion does not stop the project.
- Own images and artifacts: `deployment/ci-cd`, *Artifacts*. Foreign signatures are checked.
- Developer computers count as part of the system: encrypted disk, updates, screen lock, limited user account, protection against malware, remote deletion where possible, no production data.

## Backups

- 3 copies, on 2 kinds of storage, 1 of them elsewhere and unchangeable. The production account cannot delete them. They are encrypted, with the key kept elsewhere.
- Backups lie only in countries permitted for the data (`security/data-protection`, *Storage inside the country*).
- Restoring is tried automatically and regularly; what was never restored does not count as a backup.
- Included are databases, files, git repositories, documents, configuration, released artifacts and, separately protected, keys.
- State how much data may be lost (RPO) and how long restoring may take (RTO).

## Monitoring and emergencies

- What is measured and how alarms work: `deployment/monitoring`. Course of an emergency: `workflow/maintenance`, *Emergencies*.
- Alarms for failed logins, new administrators, changed firewall rules, unusual outgoing traffic, missing backups and expiring certificates.
- The project file states who is called, how systems are isolated, how keys are replaced, and who informs customers and authorities.
