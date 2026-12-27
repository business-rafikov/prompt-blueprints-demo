# Containers

Applies when the project, its tools or its tests run in containers. A container is not a security boundary like a separate computer: all containers share the kernel of the host.

## Podman first
**MUST:** run containers with **Podman, rootless** (as an ordinary user), wherever possible: development, tests, CI and production.

- **Why:** Docker normally has a central service with the rights of `root`. Whoever can reach its socket, or belongs to the group `docker`, controls the whole host. Rootless Podman has no such service, and a process that breaks out of a container has only the rights of an ordinary user.
- **Docker is used only when Podman cannot do the task:** a required platform or tool does not support it, or a documented attempt failed. This needs the user's approval, with the reason (`main/approvals`), and then the section *If Docker is necessary*. "Docker is already installed" or "the instructions use Docker" is not a reason.
- If Podman is missing on the user's computer, propose installing it. If a temporary environment such as a cloud session offers only Docker, it may be used there for tests; say so in the report, because the result does not prove that the project works with Podman.
- Files stay usable by both: standard Compose format and OCI images, no features of only one tool without need. Commands in the documents use `podman`.
- Tests in CI use the same tool as production.

### Differences to consider
- **Image names in full,** with the registry: `docker.io/library/nginx`, not `nginx`.
- **Compose:** `podman compose` calls a separate program (`docker-compose` or `podman-compose`), which must be installed. Name the tested one and its version in the project file. For permanent services on a Linux server, systemd units (Quadlet) are the usual way.
- **Ports below 1024** are not available to ordinary users: use a higher port behind the reverse proxy.
- **Files in mounted folders** belong to shifted user numbers. Set the owner correctly (`:U`, `--userns=keep-id`) instead of opening the rights for everybody. With SELinux, use `:Z` or `:z`; never switch SELinux off.
- **Start after a reboot** needs a systemd unit and, for an ordinary user, `loginctl enable-linger`.
- **Health checks in the image** (`HEALTHCHECK`) are not part of the OCI format. Define them in the Compose file or unit.

## Rules for every container
The rules apply to Podman and Docker, also in development.

**Images**
- Only official or verified sources, as small as possible, fixed by version **and** digest, never `latest`. Update them regularly, because a fixed image receives no corrections by itself.
- Build in several stages: compilers, package managers and test tools are not in the final image.
- **NEVER** put secrets into an image: not through `COPY`, `ARG` or `ENV`, not even if a later layer deletes them. Builds receive them through `--mount=type=secret`.
- `.containerignore` or `.dockerignore` excludes `.git`, local settings, secrets and test answers.
- Scan images for known vulnerabilities before every release (`dev/automatic-checks`).

**Rights**
- The process runs as an ordinary user inside the container too (`USER`), also with rootless Podman.
- Remove all capabilities (`cap_drop: ALL`) and add only the needed ones. Set `no-new-privileges`.
- The file system is read-only; writable places are named volumes or `tmpfs`.
- Limits for memory, processors and number of processes, so that one container cannot stop the host.
- **NEVER:** `--privileged`, switching off seccomp, AppArmor or SELinux, the network, process or user area of the host (`--network host`, `--pid host`), or mounting the socket of Docker or Podman into a container.
- Mount only the needed folders, read-only where possible. Never the root, home or system folders of the host.

**Network**
- Only the entry point publishes a port. Databases, queues and internal services are reachable only inside the network of the project.
- In development, publish on `127.0.0.1`, not on all addresses.
- Separate networks for parts that do not need each other. Parts that process untrusted files have no way to the internet.

**Secrets and data**
- Give each container only its own secrets, preferably as files (`secrets`) rather than environment variables, which are visible in `inspect` and in child processes.
- Lasting data is in named volumes and is part of the backup. **NEVER** delete volumes (`down -v`, `volume prune`, `system prune`) without the user's approval.

## If Docker is necessary
- Prefer Docker's own rootless mode. If that is impossible, use at least `userns-remap`.
- The socket is **NEVER** opened over a network without TLS and client certificates, and never given to a container. Membership in the group `docker` equals `root`: only for accounts that may have it.
- Published ports go past the usual firewall rules of the host (`ufw`, `firewalld`). Bind them to a certain address and test from outside which ports are open.
- Keep the engine and `runc` or `containerd` up to date, because known break-outs concern them.
- Docker Desktop has its own licence terms and is paid for larger companies: ask the user first (`legal/licenses`). Podman Desktop is a free alternative.
- Record in the project file which part needs Docker, why, and when this is examined again.
