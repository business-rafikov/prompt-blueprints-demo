# Infrastructure

Rules for the network and the organization around the system: who can reach what, and who may do what. Single servers: `main/operating-system`.

## Network
- **Zones:** public entry (reverse proxy, load balancer), application, data, administration, and development separately. Between zones only named connections are open; everything else is refused.
- Only the public entry has a public address. Databases, storage, queues, administration pages and container platforms are **NEVER** directly reachable from the internet, not even temporarily.
- Administration only through a VPN or an access service with a second factor, with personal accounts.
- Being in the internal network is not proof of permission: internal services check identity too, and connections between machines are encrypted.
- **Outgoing** connections are refused by default for servers and limited to named destinations. The address for metadata of cloud providers (`169.254.169.254`) is blocked for applications and containers that do not need it.
- The public entry ends TLS (1.2 or higher), limits size, time and number of requests, and has protection against overload.
- Rules apply to IPv4 **and** IPv6. DNS entries of removed systems are deleted, because others could take over the address.
- Production, test and development share no networks, accounts, keys or databases.

## Accounts and organization
- Domain, DNS, hosting, repository, registries, app stores and e-mail belong to the owner's organization, not to a private account of a developer. At least two people can get access in an emergency.
- One person, one account, with a second factor, preferably a passkey or hardware key. Rights by role, as few as possible, reviewed at least every 6 months.
- People who leave lose access on the same day, and shared secrets they knew are replaced.
- Programs and CI have accounts of their own with short-lived rights (OIDC) instead of permanent keys.
- An agent gets its own limited account. **NEVER** give it the personal administrator account or production rights without approval for the task.
- Changes of production are traceable: who, what, when, why. Important ones need a second person where the team is large enough.

## Supply chain
- Images and packages come through a registry of our own or a cache where possible, so that a foreign failure or deletion does not stop the project.
- Published images and artifacts are signed, and have a list of contents (SBOM). Foreign signatures are checked.
- Developer computers count as part of the system: encrypted disk, updates, screen lock, no production data.

## Monitoring and emergencies
- Alarms for failed logins, new administrators, changed firewall rules, unusual outgoing traffic, missing backups and expiring certificates.
- Backups: 3 copies, on 2 kinds of storage, 1 of them elsewhere and unchangeable. The production account cannot delete them. Restoring is tried regularly.
- The project file states who is called, how systems are isolated, how keys are replaced, and who informs customers and authorities.
