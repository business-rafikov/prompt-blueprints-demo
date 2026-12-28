# Operating system

Rules for Ubuntu on servers, virtual machines and in containers. They apply to other Linux distributions in the same sense. Images: `environment/containers`, *Base image*. Network: `environment/infrastructure`.

## Version

- Production uses an LTS version in its standard support period. Interim versions (9 months of updates) are **NEVER** used for it.
- The project file names the version and the end of its support. Plan the change at least 6 months before; after this date the system gets no security updates without a contract.
- Standard support covers the component `main` for 5 years. Packages from `universe` get only voluntary updates by the community, without a promise.
- A container uses the **kernel of the host**. Updating the image does not correct the kernel, and updating the host does not correct the packages in the image: both are updated separately.

## Packages and libraries

Use the first source that is sufficient:

| Order | Source | Condition |
|---|---|---|
| 1 | Ubuntu `main` | None |
| 2 | Ubuntu `universe`, `multiverse`, `restricted` | Ubuntu Pro, or the package is on the list of packages we watch ourselves; licence checked |
| 3 | Official repository of the vendor (for example the database or language) | The version from Ubuntu is not sufficient, or the vendor promises faster corrections; approval |
| 4 | PPA, single `.deb`, own compilation | Only if nothing else exists; approval with the reason and a person responsible for updates |

- **NEVER:** `curl … | bash`, repositories without a signature (`trusted=yes`, `--allow-unauthenticated`), `apt-key`, or packages of another Ubuntu version or distribution.
- Installing a package runs its scripts as `root`. A foreign repository is therefore trusted with the whole system.
- **Vendor repositories:** HTTPS; the key from the vendor's own site, its fingerprint compared, in a file of its own under `/etc/apt/keyrings/` and bound with `Signed-By`; pinning, so that the repository can deliver only the packages needed and does not replace those of Ubuntu.
- A vendor repository is not covered by Ubuntu's updates nor by Ubuntu Pro. Record the vendor's support period, and include the repository explicitly in the automatic updates or update it by a fixed procedure.
- Self-installed libraries in `/usr/local` or `/opt` are invisible to `apt` and to many scanners: list them with version, source and responsible person, or avoid them.
- Install only what is needed (`--no-install-recommends`), and remove compilers and unused packages from production.
- **Inventory:** `pro security-status`, `pro security-status --thirdparty` and `--unavailable` show how many packages come from which source, also without a subscription. Every foreign or no longer available package needs a reason in the project file, otherwise it is removed.

## Updates

- Security updates are installed automatically (`unattended-upgrades`). Check that this really happens, also for enabled additional sources.
- Services using an updated library are restarted, and the host is restarted after kernel updates, in a planned time window. Livepatch shortens the risk but does not replace the restart.
- Known, exploited weaknesses in reachable services are corrected within days; the project file states the periods by severity.

## Exposed services

- **Nothing listens without need.** After every installation and in every security audit, list listening services (`ss -tulpn`), scan the ports from outside, also over IPv6, and compare both with the list in the project file. An unexpected service is stopped and removed.
- Internal services (database, cache, queue, metrics, administration, `cups`, `avahi`, `rpcbind`) listen on `127.0.0.1`, a socket file or the internal network, and need a login there too.
- **Firewall:** `ufw` is installed but switched off by default. Switch it on: refuse incoming by default, allow only the needed ports, limit outgoing connections of servers with sensitive data. Allow SSH first, so that nobody locks themselves out. Containers can bypass it: `environment/containers`.
- **SSH:** keys only (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`, unless it is used for a second factor), `PermitRootLogin no`, named accounts, `AllowGroups`, reachable only through VPN or a jump host. Check with `sshd -T`, because files in `sshd_config.d/` can override each other.

## Hardening

- Each service runs as its own user without a login shell, with systemd restrictions (`NoNewPrivileges`, `ProtectSystem=strict`, `PrivateTmp`, `CapabilityBoundingSet`).
- **AppArmor** stays on. Ubuntu since 23.10 limits user namespaces for ordinary users. If rootless Podman or a browser fails because of this, correct the AppArmor profile; **NEVER** switch the protection off for the whole system.
- `sudo` only for named people and only for what they need. No shared accounts. Second factor for administration.
- Encrypted disks for laptops and servers with personal data. Exact time (`chrony`). Logs are sent to a separate system.
- For higher requirements, use the CIS Benchmark or the Ubuntu Security Guide (part of Ubuntu Pro) and record deviations.
- Servers are set up by code (for example cloud-init, Ansible or Terraform), not by hand, and are replaced rather than repaired after a break-in.

## Ubuntu Pro

Security updates for `main` and `universe` for 10 years, longer with an add-on; also Livepatch, certified cryptography (FIPS) and hardening tools. **Decide deliberately** with the user and record the decision.

- **Use it** when packages from `universe` are in a production system, when a version must be used after its standard support, or when a customer or law demands FIPS or CIS. **Not needed** if the product uses only `main`, distroless images or another supported distribution.
- **Cost:** paid per machine. A free subscription covers a few machines. Whether the owner's company may use it is decided by the current terms, not by the agent.
- **Containers:** the host must have the subscription. Images that contain packages from Pro may be run **only on machines covered by Pro**. They are therefore **NEVER** published, delivered to a customer without an own subscription, or offered as a service to third parties, before the user has clarified this with Canonical.
- **Building:** the token is a secret. Pass it with `--mount=type=secret`, preferably as a short-lived guest token. Attach, install, detach and remove `ubuntu-pro-client` in **one** `RUN` instruction, so that no layer contains the token.
- Enable only the needed services. Attaching alone corrects nothing: install the updates and check with `pro security-status`.
- Prices and terms change: check them at the source before deciding.

## Paid support without Ubuntu Pro

Options, if security updates or help are needed without Pro. All cost money and need approval.

| Option | Suitable for | Consider |
|---|---|---|
| Moving to a supported LTS version | Nearly always the first choice | Costs work, but no lasting dependency |
| Extended support by another vendor (for example TuxCare) | Old versions that cannot be replaced yet | Foreign repository with `root` rights: rules for vendor repositories apply. Which packages, how fast, until when? |
| Support by the maker of a component (database, language, web server) | A critical component, faster corrections and help | Covers only this component |
| Local company or freelancer | Administration, emergencies, small systems | Provides help, but normally no security updates of its own. Contract with response time, personal access, confidentiality |
| Managed service of a cloud provider | Databases, container platforms | The provider maintains the system; dependence and data location (`security/privacy`) |
| Distribution with a paid contract (Red Hat, SUSE) | Customers who demand a certified platform | Change of the platform |

- Before signing: list of covered packages and versions, time until correction by severity, source of the corrections, signature of packages, end of contract, liability, processing of data.
- Canonical's telephone and ticket support is offered as an addition to Ubuntu Pro, not instead of it.
- Extended support buys time for a change. It is recorded with an end date and not renewed silently.
