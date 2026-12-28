# CI/CD

The automatic way from a change to the running system: checking (*continuous integration*), building, delivering (*continuous delivery*). Read with it:

| Subject | Topic |
|---|---|
| Which checks exist, and at which level they run | `dev/automatic-checks`, `qa/qa` |
| Build, versions, dependencies | `main/build-logic` |
| Permission to release, version numbers, changelog | `dev/release` |
| Highest costs | `business/financing` |
| The three environments in a cloud | `deployment/cloud` |
| Images, clusters | `environment/containers`, `deployment/kubernetes` |

## Solo mode

**In solo mode there is no CI** and no pipeline on a platform (`dev/repository-branches`, *Options: mode*). Instead:

- The pre-commit hook and the quick check run before every commit or push; the full check runs before a release and after large tasks, with the same commands that a pipeline would use.
- Dependencies are checked for new vulnerabilities at the start of a session, if the last check is older than a week.
- **Delivery is one documented script,** started only after the user's approval, from a clean copy of the committed state. It follows *Steps for each environment*.
- *Secrets*, *Artifacts*, *Delivery* and the approvals apply as far as the script does these things. Everything about workflows, runners and actions does not apply.

The change to team mode is the moment to build the pipeline. All other sections describe team mode.

## Principles

- **The pipeline is the only way** into testing and production. Nobody deploys from an own computer, and an urgent correction uses the same pipeline.
- **Its definition is code** in the repository, checked like code. Settings on the platform that are not in files (protected branches, environments, approvals) are listed in the project file.
- **The same commands as on the developer's computer.** The pipeline calls the documented commands (`dev/local-deployment`) and contains no second definition of the checks and no hidden logic. This also makes a change of the platform possible.
- **Build once, deliver many times:** the tested artifact goes unchanged through all environments. Only the configuration differs (`environment/environment`).
- A red main branch is repaired or taken back before anything else.
- **NEVER** make a pipeline green by skipping, repeating until it passes, `continue-on-error` or deleting checks (`dev/automatic-checks`, `qa/qa`).

## Stages

| Stage | When | Content | Aim |
|---|---|---|---|
| **1. Quick check** | Every change | Format, types, static analysis, unit tests, secrets, licences, project rules | Time: `qa/qa` |
| **2. Full check** | Before merging or releasing, by budget (`business/financing`) | Integration and contract tests with real databases, browser tests, vulnerabilities of dependencies and images | Below 30 minutes |
| **3. Build** | After passed checks | Artifact or image from a clean copy, list of contents, signature | Once per commit |
| **4. Development, testing** | Automatic, if the user has permitted it once | Deliver, migrate, test the main functions | Same steps as production |
| **5. Production** | **Only after the user's approval of this version** | *Delivery to production* | Way back ready |
| **Regularly** | Daily or weekly | New vulnerabilities, outdated packages, unused resources, slow tests | Finds what changes without us |

- Cheap and frequently failing checks come first; independent ones run at the same time.
- In a repository with several parts, only the affected ones run, but before a release all.
- Tests use the same container tool, the same database and the same main versions as production.
- **Every job has a time limit.** A newer run of the same branch cancels the older one, but **never a running delivery**. Only one delivery per environment at a time.
- An unstable test is a defect (`qa/qa`), not a reason for automatic repetition.
- Results are readable: which check, which file, which topic holds the rule. Reports of tests are kept as artifacts for a short period.

## Security

The pipeline can read secrets and change production. **It is as valuable a target as production itself.** All ten points of the OWASP Top 10 CI/CD Security Risks apply (`qa/standards`).

### Rights

- The token of the platform is **read-only** by default; a single job receives more, exactly what it needs.
- **No permanent keys** for clouds and registries, but short-lived rights through OIDC. The role accepts only the exact repository **and** the exact environment or branch, never a wildcard for the repository. Each environment has its own role.
- GitHub uses subject names with unchangeable numbers for new repositories since July 2026: check the current format in its [documentation](https://docs.github.com/actions/reference/openid-connect-reference) before writing the condition.
- Building and delivering are separate jobs. The one that runs foreign code (dependencies, tests) has no right to deliver.
- **NEVER** let a workflow push to the main branch, merge or approve, unless the project file permits it.
- Changes of the pipeline need the review of a person who is responsible for it (`CODEOWNERS` or similar).

### Secrets

- Stored separately for each environment, and only the job that needs them receives them. Those of production need an approval.
- Files such as `keystore.properties` are created during the run with narrow rights and deleted at the end, also after a failure. They are never in artifacts, caches, images or logs.
- Hiding in the log is only a help: changed values (Base64, parts) are not recognized. Do not print environment variables, and no `set -x` in steps with secrets.

### Code from outside

- Contributions from outside run without secrets, without write access and **never on own runners**. The first run of a new contributor needs approval.
- Triggers that run foreign code with the rights of the repository (`pull_request_target`, `workflow_run` in GitHub) are avoided. If one is necessary, the foreign code is not checked out or run.
- **Foreign values** (title, name of the branch, comment, commit message) reach a script only through environment variables, never by insertion into the text of the command.
- Results of such runs (artifacts, caches) are untrusted input for later jobs.

### Actions and tools of others

- Each one needs approval like a library, and is fixed to the **complete commit**, not to a tag, which can be moved. A comment names the version. A tool proposes updates; waiting time as in `main/build-logic`, *Versions*.
- Few and known sources. A short own script is often better than a foreign action.
- Programs loaded during the run: fixed version **and** checksum, never `curl … | bash`.
- A linter for workflows runs in the quick check (for example actionlint and zizmor for GitHub).

### Runners

- Each job begins in a fresh environment that is deleted afterwards. Runners of the provider are the simplest choice.
- **Own runners** only for a reason (special hardware, closed network, costs), for private repositories, temporary (*ephemeral*), without permanent rights, in a separate network. A socket of the container tool or `privileged` gives the job the whole computer.
- Outgoing connections are limited to known targets where possible, at least in jobs with secrets.

### Caches and artifacts

- The key of a cache contains the checksum of the lock file. A cache is never the source of what is delivered: the release is built without it or from checked packages.
- Short period for keeping, because artifacts cost money and can contain internal data. In public repositories everybody can read artifacts and logs.

## Artifacts

- Named by version **and** commit. Commit, build and artifact are connected and can be traced. A published version is never overwritten.
- **Signed, with a list of contents (SBOM) and proof of origin** (*provenance*, SLSA). Before delivery, signature and origin are checked: a signature that nobody checks protects nothing.
- The proof says **where** something was built, not that it is harmless: checks of contents remain necessary.
- Publishing to registries with short-lived rights (*trusted publishing* at npm, PyPI and others) instead of a stored token.
- Images are delivered by digest, not by tag.

## Delivery

### Steps for each environment

1. Check approval, signature, configuration and free space **before** the first change.
2. Create a backup or restore point if the database is changed.
3. Migrations run once, as a separate step, and are compatible with the previous version (`data/sql`).
4. Start the new version beside the old one, wait until it is ready, then switch.
5. Test the main functions automatically, including login and rights with a second user. A security scan of the running application only if the user has approved it as a permanent check (*Permission and costs*).
6. Observe, then remove the old version. Record version, commit, time, person and result.

- A failure at any step stops the delivery and leaves a working system.
- All steps can be repeated without damage. The complete way, including the way back, is tried in testing before it is used in production.

### Delivery to production

- **MUST:** the user approves exactly this version, at the platform through a protected environment. `dev/release` states what must be fulfilled before.
- **In small steps:** first a small group or part of the requests, compared with goals (`deployment/monitoring`), then extended or taken back (*canary*). For small systems, switching between two installations is sufficient (*blue/green*).
- **Automatic way back** if errors or response time exceed the limits. This must be switched on: in ECS, for example, the *deployment circuit breaker* is off by default.
- The way back is one command, takes minutes, and is tried regularly. If the database prevents it, this is known **before** the delivery.
- No delivery shortly before a time without staff, except for urgent corrections. For these the check may be shorter; what was left out is done afterwards.
- **Feature switches** separate delivery from activation. Each has an owner, an end date and a safe value if the service fails. They are decided on the server.

### Special kinds

| Kind | Difference |
|---|---|
| **Mobile apps** | No quick way back: delivery in stages by percentage, switches on the server, lowest supported version. Signing keys and store accounts: `dev/release` |
| **Several services** | Each has its own pipeline. Contract tests before each delivery (`main/architecture`, *Rules for services*) |
| **Cluster** | The desired state stands in git, and a program in the cluster applies it (GitOps). The pipeline then needs no access to the cluster |
| **Infrastructure** | First show the plan, then approval, then apply exactly this plan (`environment/infrastructure`, *Described in files*) |
| **Libraries** | A published version cannot be taken back: test the package from outside before publishing |
| **Data and models** | Check of the data and quality against a fixed limit are stages of their own (`coding/libs/python-data-science`) |

## Permission and costs

- **Every new check, scan or service in the pipeline needs the user's approval,** above all if it costs money, attacks a system (`dev/scanners`) or sends data to others. The request names the expected cost per month.
- Workflows that cost money or publish something start only by hand. Exceptions: the usual checks within the chosen budget (`business/financing`), and delivery to development and testing that the user has permitted once.
- Limits enforced by the platform: time per job, number of parallel jobs, spending limit. Expensive systems (macOS, large runners) only where necessary.
- An agent may read results, repair the cause of a failure and propose changes of the pipeline. It does **not** start deliveries, approve, or read or change secrets.

## Observe

- Duration, share of failures and waiting time are looked at monthly. Slow checks are accelerated or moved to a later stage with the user's agreement, not removed.
- Useful for the whole way: how often is delivered, time from commit to production, share of deliveries with problems, time until repair (*DORA metrics*, not to be confused with the EU regulation).
- Alarm if the main branch is red, a regular run has not taken place, or a delivery stops halfway.

## Tests of the pipeline

- [ ] A deliberate violation of each check stops it.
- [ ] A job without approval cannot reach secrets of production.
- [ ] A contribution from outside gets neither secrets nor write access.
- [ ] An artifact with a wrong or missing signature is refused.
- [ ] The way back works, including the database.
