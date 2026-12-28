# Kubernetes

Rules for running containers in a cluster. The rules for images are in `environment/containers`. **MUST:** follow the documentation on kubernetes.io for the installed version and the Pod Security Standards, profile *Restricted* (`main/standards`).

## Is it needed?

Not for a few simple services: one server with Podman and systemd, or a managed container service, costs less work. Reasons are many services, automatic scaling, or several teams. The decision belongs to the user. Prefer a managed cluster to an own one.

## Security

- The namespace enforces *Restricted*: `runAsNonRoot`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`, `seccompProfile.type: RuntimeDefault`. Also `readOnlyRootFilesystem: true`.
- **Network:** without rules every pod reaches every other. Begin with refusing incoming and outgoing traffic in every namespace, then allow single connections, including DNS. Check that the network plugin really enforces the rules.
- **Secrets** are only encoded, and by default not encrypted in the cluster's store: switch on encryption or use an external secret store. Who may create pods in a namespace can read its secrets.
- Every application has its own service account with the smallest rights; `automountServiceAccountToken: false` if it does not use the interface of the cluster. No `cluster-admin` for applications or daily work.
- Interface of the cluster and dashboards are not public. Only signed images from permitted registries, by digest.

## Applications

- Keep no state in the container. State is in databases, storage or queues.
- Probes: *readiness* (may receive requests), *liveness* (must be restarted; does not check foreign services, otherwise a failure spreads), *startup* for slow starts.
- End cleanly: on `SIGTERM` accept nothing new, finish running work, close connections, within the time limit.
- `requests` for processor and memory and a limit for memory are always set. At least two copies on different nodes, with `PodDisruptionBudget`, for what must not fail.
- Several copies start at the same time: migrations of the database run once, as a separate job.
- Regular jobs are `CronJob` with `concurrencyPolicy`, time limit and alarm.
- **Access from outside:** Gateway API for new systems. The Ingress interface is frozen, and the program *Ingress NGINX* has been without security updates since March 2026: replace it.

## Operation

- The state of the cluster is described in git and applied by a program; changes by hand are found and undone.
- Current, supported version; read the notes on removed interfaces before every update.
- Scaling uses values that fit the load (requests, length of queues), with an upper limit and an alarm for costs.
- Searching for faults: temporary containers (`kubectl debug` with a restricted profile), recorded, for a limited time.
