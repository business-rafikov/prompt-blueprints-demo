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
| Alarms and goals for availability and speed | `deployment/monitoring` |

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
- Regions are chosen by the user, because of data protection (*Place of storage*), distance to users, price and available services.

### Place of storage

Some countries demand that personal data stays inside, or is first stored inside: levels and countries in `data/data-protection`, *Storage inside the country*. **MUST:** clarify this before choosing the provider, because it can exclude a provider completely.

1. **Check the provider for each country:** Is there a region **in the country**, not only near it? Are all needed services available there? Who operates it, and under which law?
   - **Russia:** the large American providers have no region there. The main database needs a Russian provider or an own server.
   - **China:** regions of AWS and Azure in the mainland are run by Chinese companies, with separate accounts, contracts and rights. Public websites need a registration (ICP).
   - "Sovereign" clouds in the EU reduce access from outside; whether this is needed is decided by the user.
2. **Choose the architecture:**

   | Pattern | When | How |
   |---|---|---|
   | **One region** | All countries permit it (level 4) | Region in the strictest country or group, for example in the EU |
   | **Cells by region** | Levels 1 to 3 for one or more countries | Per region an account of its own with application, database, keys, backups and logs. The same code and version everywhere. A small directory without personal data leads each user to their cell |
   | **First inside, copy outside** | Level 2, if the copy is really needed | The application writes to the database in the country first; only permitted fields are passed on afterwards |

3. **Enforce the place, do not only configure it:**
   - rules of the organization (*service control policies*) forbid all other regions for the accounts of a cell;
   - copies between regions, snapshots, replicas and global tables only to permitted regions; keys (KMS) belong to one region;
   - **watch hidden paths:** distribution network and its logs, global services, central logging, monitoring, e-mail, AI services that process in other regions (*cross-region inference*), support access of the provider;
   - people and programs outside the country have no access to personal data, or only by the way the user has permitted.
4. **Backups and failure:** the second copy lies in another data centre or another **permitted** region. If the country has only one region, the user decides between a second provider in the country and a higher risk.
5. **Prove it:** a daily check lists the region of all storage, databases, snapshots, logs and keys, and compares it with the project file. A difference is an alarm.

- Only values without personal data are brought together centrally: totals, technical metrics, costs.
- Moving a person from one cell to another is a prepared process: copy, check, switch, delete in the old one, record.
- Trials with real data in a wrong region are a breach, also if they are deleted at once (`data/data-protection`, *Breach of protection*).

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

### Recording

- Actions in all accounts and regions are recorded (CloudTrail), as is every change of configuration. Detection of attacks (GuardDuty or comparable) is on.
- State retention for all logs; without it they are often kept and paid for without end.

### Alerts against overuse of resources

**MUST:** all four levels are set up in **every** account **before** the first resource is created, by the same code as the resources. Typical causes of overuse: endless loops, scaling without a limit, forgotten resources, attacks, stolen keys.

| Level | Reacts after | What it finds | Set up with (AWS) |
|---|---|---|---|
| **1. Hard limits** | At once | Prevents overuse | Quotas, highest size of scaling, permitted types and regions, limits per user |
| **2. Usage alerts** | Minutes | Sudden growth, before it appears in the costs | CloudWatch alarms on the values below and on the used share of quotas |
| **3. Unusual costs** | Up to a day | Costs that differ from the usual pattern, also of forgotten services | Cost Anomaly Detection |
| **4. Cost limit** | Many hours | The monthly sum | Budgets |

- **An alert alone does not stop anything,** and cost data is old: AWS Budgets, for example, usually updates every 8 to 12 hours. Therefore levels 1 and 2 are the real protection, and levels 3 and 4 find what they missed.
- Before creating something, state the monthly cost including data transfer, addresses, NAT gateways, logs and backups.

**Cost limit (level 4)**

- Every account has a monthly limit agreed with the user, with alerts at 50 %, 80 % and 100 % of the real costs and at 100 % of the forecast. In addition a daily limit: one thirtieth of the monthly one, with a reserve stated in the project file.
- One further limit each for expensive services (AI, databases, data transfer) by service or label.
- AI tests and CI during development: `main/financing`.

**Usage alerts (level 2)**

Starting values; after some weeks, replace them with values from the real use. "Usual" is the average of the same hour in the last 7 days.

| What | Alert when |
|---|---|
| Quotas of the provider | 80 % used |
| Scaling | Highest number reached for 15 minutes |
| Functions | Calls or simultaneous runs 3 times the usual; a function calls itself again |
| Queues and events | Messages return repeatedly; number grows for 30 minutes |
| Data transfer to the outside, NAT gateway | 2 times the usual |
| Storage and logs | Growth per day 2 times the usual |
| Database | Storage or computing units at 80 % of the set maximum |
| AI services | Tokens or calls per hour at 80 % of the limit in `main/ai`, *Costs and limits* |
| Number of running resources | Above the expected number; any in a region that is not used |
| Too little use | Processor below 5 % for 7 days, unused disks, addresses and load balancers: weekly report instead of an alert |

**Reaction**

- Each alert names account, service, resource, current and usual value, estimated cost per day, owner and instructions. General rules for alarms: `deployment/monitoring`, *Alarms*.
- Alerts reach at least two people through two ways, for example e-mail and messenger. For the cost limit one of them is the person who pays.
- **Development and testing stop automatically:** at 100 % of the limit, new resources are forbidden and running ones are switched off, for example with *budget actions* in AWS. Data is not deleted.
- **Production is never switched off automatically** as a whole. Automatic are only prepared, harmless steps: hold scaling, slow down single users, switch off unimportant or expensive functions. A person decides the rest.
- Suspicion of a stolen key: lock the key at once, then search for the cause (`main/infrastructure`, *Monitoring and emergencies*).
- Raising a limit needs the user's approval. **NEVER** silence an alert or raise its value only because it comes often: correct the cause.

**Proof**

- Every alert is triggered once on purpose after it is set up, for example with a very low value, and must arrive. Repeat every six months and after a change of people.
- The absence of data is an alert too, so that a broken measurement does not look like zero use.
- Costs by service are looked at weekly in the first month and monthly afterwards.

## Development

- Everything that can be tested on the own computer is tested there first (`dev/local-deployment`). The cloud is for what cannot be imitated: rights, networks, managed services.
- Smallest sizes, one data centre, no reserved capacity.
- Temporary environments, for example for one pull request, are created automatically and deleted at the latest after 7 days, including storage, addresses and logs.
- Trials with rights or networks happen only here, never in testing or production.
- Resources without owner or after their end date are reported weekly and deleted after the user's approval. The limits for costs and sizes are the lowest of all environments.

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
- [ ] All four levels of *Alerts against overuse of resources* are set up, and every alert has arrived in a trial.
- [ ] Every place with personal data is in a permitted country, proven by the check in *Place of storage*.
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
- **Backups:** restoring to any point in time for databases, versions for storage, and an unchangeable copy in another account and, where *Place of storage* permits, another region.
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
| Cost limit | Budgets, with actions | Budgets; *spend caps* pause some services | Cost Management budgets, with action groups |
| Unusual costs | Cost Anomaly Detection | Anomaly detection in Billing | Anomaly alerts in Cost Management |
| Usage alerts | CloudWatch, Service Quotas | Cloud Monitoring, Cloud Quotas | Azure Monitor, quotas |
