# Cloud

Rules for running a project in a cloud such as AWS, in three environments: **development**, **testing** and **production**. AWS names are examples; in other clouds the comparable service is used.

**MUST:** follow the [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) or the comparable guide of the provider, and the CIS Benchmark for the cloud account (`main/standards`).

This topic contains only what is special in a cloud. Always read with it:

| Subject | Topic |
|---|---|
| Networks, certificates, accounts of people, backups | `main/infrastructure` |
| Versions, way back, delivery in small steps | `main/release` |
| Images and containers | `main/containers`, `deployment/kubernetes` |
| Secrets, web, APIs | `main/security` |
| Alarms and goals | `deployment/monitoring` |

## The three environments

| | Development | Testing | Production |
|---|---|---|---|
| **Purpose** | Try out changes | Prove that a release works | Real users |
| **Built like production** | Same kinds of services, smallest size | Same structure and settings, smaller size | – |
| **Data** | Invented | Invented, in realistic amounts | Real |
| **Deployment** | Automatic after merging, if permitted | Automatic after passed checks, if permitted | Only after the user's approval of this release |
| **Rights of developers** | May change resources within limits | Read; changes only through the pipeline | Read without personal data; changes only through the pipeline |
| **Rights of agents** | As developers, with an own role | Read | None without approval for the task |
| **Reachable from** | VPN or login | VPN or login | Public entry only |
| **Failure of one data centre** | May stop | May stop, except when this is tested | Continues |
| **Backups** | Not needed: created anew from code | Only if creating the data is expensive | Complete, restoring is tried |
| **Outside working hours** | Switched off | Switched off | Always on |

- Automatic deployment to development and testing is permitted once by the user, in the project file.
- **NEVER** use production for trying something out, and **NEVER** copy production data into another environment.

## Rules for all environments

### Accounts

- **MUST:** production has a cloud account of its own, separate from development and testing (AWS Organizations; in other clouds a project or subscription). An account is the strongest border: a mistake or a stolen key in development cannot reach production.
- The central management account contains no applications. Logs and backups are in separate accounts, which the application accounts cannot change or delete.
- Limits for the whole organization (*service control policies*) forbid what nobody may do: switching off logging, leaving the permitted regions, making storage public, using the owner account (`root`).
- Regions are chosen by the user, because of data protection, distance to users, price and available services.

### Rights

- People log in through a central login with a second factor and receive temporary rights (IAM Identity Center). **NEVER** create permanent access keys for people.
- Applications use roles, never stored keys. Each service has its own role with exactly the needed actions and resources; no `*` for both.
- **The pipeline** gets short-lived rights through OIDC. The role accepts only the exact repository **and** the exact environment or branch, never a wildcard for the repository. Each environment has its own role.
- GitHub uses subject names with unchangeable numbers for new repositories since July 2026: check the current format in its [documentation](https://docs.github.com/actions/reference/openid-connect-reference) before writing the condition.
- `root` has hardware keys, no access keys, and is not used for work. In member accounts its credentials are removed.

### Description in code

- **MUST:** all resources are created by code (`main/infrastructure`, *Described in files*). The console is only for looking; anything created there for a trial is deleted the same day.
- The same code creates all environments. Differences are only values such as size, number and address, in one file per environment.
- Each environment has a state file of its own, protected separately.
- Every resource carries labels: project, environment, owner, cost purpose, and an end date if it is temporary.
- Check the code before applying it: format, validity, security scan, and the plan shown in the pull request.

### Choice of services

- Start with managed services: they take over updates, backups and failures. Usual order: static files on storage with a distribution network; containers without own servers (ECS with Fargate); functions for short, irregular work; own virtual machines or Kubernetes only with a reason.
- Prefer open interfaces (PostgreSQL, OCI images, S3 interface, OpenTelemetry), so that a change of provider remains possible. A service that exists only at one provider is a decision of the user (`decisions`).
- Check that a service is still developed and open to new customers. Examples: the AWS Copilot CLI has been without support since June 2026, and App Runner has not accepted new customers since April 2026.

### Network and data

- Databases, caches and applications are in private subnets. Only the load balancer or distribution network is public. Access to cloud services goes through private endpoints where possible.
- Security groups allow single sources and ports, never `0.0.0.0/0` except for the public entry.
- Administration without open SSH: Session Manager or a comparable service with recording.
- **Storage is never public.** The block against public access is on for the whole account; public files go through the distribution network.
- Everything is encrypted at rest and in transit. Important data has a key of its own (KMS), whose use is recorded.
- Secrets are in the secret store of the cloud (Secrets Manager, Parameter Store), separately for each environment.

### Recording and costs

- Actions in all accounts and regions are recorded (CloudTrail), as is every change of configuration. Detection of attacks (GuardDuty or comparable) is on.
- State retention for all logs; without it they are often kept and paid for without end.
- **MUST:** every account has a monthly cost limit agreed with the user, with alarms at 50 %, 80 % and for the forecast. AI tests and CI: `main/financing`.
- **An alarm does not stop anything,** and cost data can be many hours old. Therefore also limit size, number and permitted types of resources, and set quotas.
- Before creating something, state the monthly cost including data transfer, addresses, NAT gateways, logs and backups.

## Development

- Everything that can be tested on the own computer is tested there first (`dev/local-deployment`). The cloud is for what cannot be imitated: rights, networks, managed services.
- Smallest sizes, one data centre, no reserved capacity.
- Temporary environments, for example for one pull request, are created automatically and deleted at the latest after 7 days, including storage, addresses and logs.
- Trials with rights or networks happen only here, never in testing or production.
- Resources without owner or after their end date are reported weekly and deleted after the user's approval.

## Testing

- Receives exactly the artifact that will go to production, in the same order of steps, including migrations of the database.
- Automatic after each deployment: test of the main functions, rights with a second user, security scan of the running application.
- **Before the first release and after large changes also:** load test with the expected maximum, failure of a data centre, restoring from a backup, way back to the previous version, complete new creation from code.
- Load and attack tests follow the provider's rules for such tests; some need registration. External systems are imitated or used in their test mode, and no message reaches real people.
- For expensive tests the size is raised for a short time and reduced automatically afterwards.

## Production

### Before the first start

- [ ] The three environments are separate, and rights were tested, including what must be refused.
- [ ] The security checklists are complete (`main/standards`), and nothing is public that is not in the list of the project file.
- [ ] Alarms reach a real person, and instructions exist.
- [ ] Restoring and the way back were tried, with measured time.
- [ ] Cost limit, quotas and highest size of scaling are set.
- [ ] The user has approved region, costs, data protection and time of the start.

### Deployment

1. The user approves exactly this version. The pipeline carries it out; nobody deploys from an own computer.
2. A fresh backup or restore point exists before the database is changed. Migrations run once, as a separate step, compatible with the old version.
3. New version beside the old one: first a small part of the requests, then all (*canary* or *blue/green*).
4. Automatic way back if errors or response time exceed the limits. This must be switched on: in ECS, for example, the *deployment circuit breaker* is off by default.
5. Check the main functions, observe for the agreed time, record version, time and result.

- No deployment shortly before a time without staff, except for urgent corrections.
- An urgent correction uses the same pipeline with a shorter check, and what was left out is done afterwards.

### Operation

- At least two data centres (*availability zones*) for applications, database and load balancer. A second region only if the permitted downtime requires it, because it is expensive and complicated.
- Scaling has a lower and an upper limit. The database, foreign services and quotas can bear the upper one.
- **Backups:** restoring to any point in time for databases, versions for storage, and an unchangeable copy in another account and, where data protection permits, another region.
- Protection against deletion is on for databases, storage and keys. A plan that deletes or replaces one of them stops until the user approves.
- Protection against overload and attacks stands before the public entry (WAF, limits, Shield or comparable).
- Emergency access: `main/infrastructure`, *Accounts and organization*. Every use causes an alarm.
- Differences between code and reality are searched daily and reported.

## Ending an environment

1. Show the user a list of all resources, data and costs.
2. Save what must be kept, after checking the retention periods (`main/privacy`).
3. After approval, first delete DNS entries, then the resources through the code.
4. Check that nothing remains that costs money: storage, snapshots, addresses, logs, keys, in **all** regions.

## Comparable services

Names change: check them with the provider.

| Purpose | AWS | Google Cloud | Azure |
|---|---|---|---|
| Separate accounts | Organizations | Projects, folders | Subscriptions, management groups |
| Rights | IAM, Identity Center | IAM | Entra ID, RBAC |
| Containers without servers | ECS with Fargate | Cloud Run | Container Apps |
| Relational database | RDS, Aurora | Cloud SQL, AlloyDB | Database for PostgreSQL, SQL Database |
| File storage | S3 | Cloud Storage | Blob Storage |
| Secrets | Secrets Manager | Secret Manager | Key Vault |
| Record of actions | CloudTrail | Cloud Audit Logs | Activity Log |
| Cost alarms | Budgets | Budgets | Cost Management |
