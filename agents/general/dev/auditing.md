# Auditing

The only home of all rules for audits. An audit searches for problems in finished work, in addition to the tests and checks of `main/qa`.

| Kind | When | Scope |
|---|---|---|
| **Looped audit** | After every major step | What the step changed |
| **Regular audits** | At fixed times and before important events | One subject in the whole project |
| **External audit** | When an agent's audit is not sufficient | Agreed with the examiner |

## Rules for all audits

- Report real findings with proof: place, effect, and how it was found. An assumption is marked as such.
- Every finding has a **severity** (critical, high, medium, low), and states probability, effect on the business and how much of the system is affected.
- **NEVER** end an audit early, or make a finding seem smaller, to finish a step. If an area could not be examined, say so.
- **Not corrected without asking:** findings whose correction needs approval (`AGENTS.md`, section 3), changes the agreed behaviour, or lies outside the scope. They are reported to the user and listed in `workflow/progress`.
- When the user asks only for a report, nothing is corrected.
- **MUST:** every audit writes its result into a **separate file** (*Reports*), also if it found nothing or was stopped. Several audits carried out together still give one file each. All rounds of one looped audit are in one file.
- **MUST:** the overview is updated in the same task (*Overview*). Without both, the audit is not finished.
- **MUST:** at the end of fitting audits, warn the user to start the recommended external scanners (*Manual scanners*, *Warning after an audit*).
- An audit by an agent does not replace an external one. Say so when reporting.

## Looped audit

**MUST:** after every major step, run a looped audit of quality, standards, security and documentation. The step is finished only when a complete round finds nothing new.

- **Major step:** a step of `dev/initial-build-sequence`, a new feature or component, or a large refactoring. Small tasks need only the usual checks.
- **Scope:** everything the step changed and everything that depends on it. The whole project is audited after the last step of the build sequence, before the first release, and when the user asks.

| Area | What is examined |
|---|---|
| Quality | Every changed file is read again: errors, special cases, coding rules, duplicates of ready solutions, deprecated features, missing tests, cost and limits. All checks run |
| Standards | Requirements of the checklists in `main/standards` that the step touches; official guides of the languages and frameworks used |
| Security | `security/security`, `security/privacy`, `environment/containers`, `deployment/kubernetes`, `environment/operating-system`, `environment/infrastructure`, `main/ai`, `deployment/cloud` and `business/legal`, *Licenses*; vulnerabilities of dependencies; secrets, for the whole project also in the git history; hostile, very large, empty and interrupted input against the running system |
| Documentation | Documents match the real behaviour, are complete, do not repeat or contradict each other, and all links work |

**The loop**

1. Examine all four areas and list the findings.
2. Correct them, with a test where possible. The rule itself is the permission for corrections within the scope of the step.
3. Run the checks and begin again with 1, because corrections cause new mistakes. Each round reads the files anew instead of relying on the round before.
4. End when a round finds nothing new in any area. Findings that wait for the user's answer do not keep the loop running.

After 5 rounds that still bring new findings, stop and report: the solution probably has a deeper problem. The step then counts as unfinished.

## Regular audits

Each is carried out before the first release, then at least as often as the table says, and when the user asks. The result is a report with a summary, the 5 to 20 most important findings and proposed steps. Corrections follow after the user's decision.

| Audit | At least | Main questions |
|---|---|---|
| Security | Every year | *Security checklists* of `main/standards`; is the threat model still correct? Open services and rights in all environments, also testing |
| **Legal** | Every year, and see *Legal audit* | Does the product meet its legal obligations, and is this proven? |
| **Bill of materials** | Every quarter, and before every release | What does the product consist of and depend on, under which licences and at what cost? See *Bill of materials audit* |
| Data | Every year | Lost, doubled or contradictory records; repairs by hand; where is delay allowed? |
| Stability | Every year, and before high load | Highest load, limits, bottlenecks, alarms, retention of logs, load test |
| **Technical debt** | Every quarter, and before a large change to an old part | Which shortcuts in code, tests and structure make every further change slower or riskier, and which are worth removing? See *Technical debt audit* |
| Legacy | Every year | Whole parts that are unused or based on outdated technology, knowledge of only one person; for each part: rebuild, isolate or keep, with cost and risk |
| Documentation | Every quarter | *Minimum documentation* of `workflow/maintenance` present and correct? No secrets in it? |

### Legal audit

**Also necessary** when the product is offered in a new country or to a new group (for example children or consumers), processes a new kind of personal data, uses a new provider or AI model, changes its prices or business model, or when an important law changes.

**The agent collects facts and names gaps. It does not decide whether something is legal:** the user does this, with a lawyer where the damage could be large. No report says "legally compliant".

First the user names countries, groups of users, business model and applicable laws. Then examine:

| Area | Questions |
|---|---|
| Licences | Does the list of `business/legal`, *Licenses* match everything really delivered: libraries, images, fonts, pictures, data, AI models? Are conditions and notices fulfilled? Has a licence changed? |
| Origin | Are the rights to all code, texts and pictures settled, also for contributions from outside and results of AI? |
| Personal data | Does the inventory of `security/privacy` match the real tables, logs, backups and network connections? Are purpose, legal basis, retention and deletion stated, and does deletion work? Also the *Automatic checks* of `data/data-protection` |
| Countries and changes | Does the list of countries match the real use? Which rows of *Regions and countries* and *Upcoming changes* in `data/data-protection` are outdated or due? |
| Third parties | Is there a contract for processing data with every provider that receives personal data? In which countries is the data? |
| Consent | Does anything unnecessary start before consent? Is refusing as easy as agreeing? Is consent recorded and can it be withdrawn? |
| Legal texts | Are the privacy policy, terms of use, information about the provider and contact present, reachable, dated, and do they describe the real behaviour? In all languages offered? |
| Sales to consumers | Are total price, subscription, extension, withdrawal and cancellation shown clearly? No misleading design (`main/ui`, *Transactions*) |
| Accessibility | Which obligations apply, and what does the last check show (`main/standards`, *Web*)? |
| AI in the product | Which duties of information, documentation or human supervision apply? Is AI recognizable to users (`main/ai`, *Security*)? |
| Industry | Do special rules apply: payments, crypto-assets, health, children, employment, gambling, maps, bookkeeping, export of encryption? Are permits needed and valid in each country? Which rows of *Standard cases by region* and *Upcoming changes* in the topics of `features` are outdated or due? |
| Names | Has the name been checked for trademarks? Are foreign names and logos used correctly (`business/legal`, *Licenses*)? |
| Audio and video | Do the formats and programs really delivered match `business/legal`, *Media formats*? Have fees or terms changed? |
| App stores | Do the declarations about data, age and encryption match the app? |
| Obligations to keep and report | How long must invoices and records be kept? Who reports a data breach to whom, and in what time? |

- For each question: *fulfilled* with proof, *gap*, *not applicable* with reason, or *for the lawyer*.
- Gaps that can cause fines, claims or a stop of sales are critical, are reported at once, and block a release until the user decides.
- Laws are looked up in the official source with their date, never quoted from memory.
- **NEVER** send personal data, contracts or confidential findings to foreign services for this audit.

### Bill of materials audit

A complete list of everything foreign that the product contains or needs. The part for software is known as SBOM (*software bill of materials*); this audit also covers external systems and costs.

**What is listed**

| Group | Examples |
|---|---|
| Libraries | Direct **and** transitive dependencies of every part: server, browser, app |
| Images and system | Base images, packages of the operating system, databases, web servers |
| External systems | Cloud services, APIs, payment, e-mail, maps, analytics, login providers |
| AI | Models, providers, datasets |
| Media | Fonts, icons, pictures, sounds, texts |
| Development | CI, hosting of the repository, build and test tools, paid programs |
| Other | Domains, certificates, store accounts, support contracts |

**What is stated for each entry**

- Name, exact version, supplier, source, purpose, and the part of the product that uses it.
- **Licence or terms of use,** and whether it is permitted for this part (`business/legal`, *Licenses*).
- **Cost:** price model, real cost per month and year, expected cost at the planned size, currency, date and source of the price, end of contract and notice period. "Free" also names the limit of the free allowance.
- State: maintained, outdated or discontinued; known vulnerabilities; end of support.
- For external systems also: which data they receive and in which country, who owns the account, what happens if they fail, and what could replace them.

Transitive dependencies need only name, version, supplier, licence and vulnerabilities.

**How it is done**

1. Programs create the lists for libraries and images from the lock files and the finished images, in the format CycloneDX or SPDX. **NEVER** write them from memory.
2. External systems, media and costs are collected from code, configuration, network connections and bills. Prices are looked up at the supplier; unknown ones are marked "unknown", never guessed.
3. Compare with the previous report, with the list in `business/legal`, *Licenses*, with `security/privacy` and with `workflow/approvals`. Correct lists that are incomplete.
4. Report as findings: missing or forbidden licences, unapproved or unused entries, vulnerabilities, discontinued products, several products for the same purpose, risen costs, contracts that end soon, and dependence on a single supplier.

- The report contains the total cost per month and year for each group, and the changes since the last report.
- The files created by programs are stored beside the report with the same name, for example `2026-03-02-release-1.4.cdx.json`.
- Account numbers, keys and confidential prices do not belong in the report (*Reports*).

### Technical debt audit

Technical debt is everything that works today but makes later changes slower, riskier or more expensive. The audit makes it visible and puts it in order; it does not aim at zero debt.

**Not here:** errors that users notice (they are defects), whole outdated parts (*Legacy*), and intentional solutions listed in `workflow/strange-solutions`, unless their reason no longer applies.

| Area | What is searched for |
|---|---|
| Code | Duplicates, very long or deeply nested parts, unused code, several ways of doing the same thing, copies of ready solutions, deviations from `coding/general-rules` |
| Generated code | Parts nobody understands or has checked, unnecessary layers, invented special cases (`coding/generated-code`) |
| Structure | Dependencies against `main/architecture`, circular dependencies, components that must always be changed together |
| Temporary solutions | `TODO` and `FIXME`, workarounds, old feature switches, old versions kept beside new ones, everything whose end date has passed |
| Suppressed checks | Switched-off rules, ignored warnings, exceptions in the type check, skipped or unreliable tests |
| Tests | Important behaviour without tests, slow tests, tests that prove nothing |
| Dependencies | Main versions behind the latest stable one, deprecated functions, own patches of foreign code. Licences, costs and vulnerabilities: *Bill of materials audit* |
| Data | Unused tables and columns, missing constraints, unfinished migrations, the same fact in two places |
| Build and operation | Steps by hand, slow build, differences between environments, configuration nobody can explain |
| Decisions | Entries in `workflow/overrides` and `workflow/decisions` whose reason no longer applies |

**What is stated for each debt**

- Place, kind, and since when it exists.
- **Cost of keeping it:** what it slows down or endangers, with proof, for example how often the place was changed and how many defects it had in the last 12 months (`git log`).
- **Cost of removing it:** small (within one task), medium (a task of its own) or large (needs a plan, `dev/planning`), and the risk.
- **Proposal:** remove now, remove with the next change to this place, plan, or accept with a reason and a date for the next look.

**How it is done**

1. Programs measure first: duplicates, complexity, unused code, test coverage, outdated dependencies, number of suppressed checks (`dev/automatic-checks`). Use the tools the project already has; new ones need approval.
2. Read the places that are **both** changed often and complicated. Debt in code that nobody changes is usually accepted.
3. Compare with the last report: what was removed, what is new, do the measured values rise or fall?
4. Sort by the ratio of the cost of keeping to the cost of removing. The report names at most 20 debts and only counts the rest.

- **NEVER** remove debt during the audit. The user decides about the list; then the rules of `workflow/maintenance`, *Refactoring*, apply.
- Decided debts become tasks in `workflow/progress` or the issue tracker. The complete list stays in the report.
- Debt that endangers security, money or data has the severity of this danger and is reported at once.
- If the measured values become worse in two reports in a row, propose a fixed share of the work for removing debt.

## Manual scanners

Recommended external programs and services that search for weaknesses, and that **only a person starts**. Checks that run by themselves: `dev/automatic-checks`.

### Why only manually

- Many of them **attack**: they send thousands of requests, create records, lock accounts or bring a system down.
- Scanning a foreign system without permission is a crime in many countries.
- Scanners read everything and are a rewarding target themselves: in March 2026 a manipulated version of Trivy stole access data from automatic builds.
- Some send code, addresses or results to a foreign service, or cost money.

### Rules for scans

- An agent **NEVER** starts one of these scanners by itself, and **NEVER** adds one to a hook, CI, a schedule or the dependencies of the project. If the user wants one of them to run automatically, it is approved as a new check (`dev/automatic-checks`) and then listed there, not here. If an audit needs such a program (for example secrets in the git history, or the list of components) and the project has no automatic check for it, the agent asks the user to start the scan and names the area as not examined until the result is there.
- **The agent prepares and evaluates:** it proposes the fitting scanner, writes the exact command with target, limits and expected duration, and reads the result file. **The user starts it.**
- **Permission first:** only own systems, or with written permission of the owner. Cloud, hosting and providers of interfaces have their own rules for tests: check them before.
- **Target is a test environment** with synthetic data that is built like production. Production only for scanners marked *looks only*, at a quiet time and with a backup, and after the user confirmed this very run.
- State the target exactly (address, port, account), with an upper limit for speed and time. Exclude deletion, payment, sending e-mail and logging out. Inform those responsible for operation beforehand.
- **Isolation:** run in a container or virtual machine of its own, without access data of the project, the cloud or the repository, except a test account made for the scan and locked afterwards.
- **Origin:** official source, latest stable version, checksum or signature checked, image fixed by its digest and not by a tag. Update the lists of weaknesses before the scan.
- **NEVER** upload code, apps, internal addresses or results to a public service without approval. Many publish what they receive.
- Licences refer to the state of December 2026: check them before use (`business/legal`, *Licenses*). These are tools that do not become part of the product.
- **Other scanners** than the listed ones need approval like any new tool.

### Kind of effect

| Mark | Meaning |
|---|---|
| **Local** | Reads only files on the own computer |
| **Looks only** | Few harmless requests, nothing is changed |
| **Attacks** | Can change data, cause failure or trigger alarms: **never against production** |

### Recommended set

For most web projects these are sufficient. Start with them before looking at the long list:

1. Gitleaks over the complete git history
2. OSV-Scanner over the lock files
3. Trivy over images and configuration
4. ZAP: first *baseline*, then the full scan with a login in the test environment
5. testssl.sh against the public address
6. Lighthouse and axe for the important pages
7. Lynis on every server

For an app also MobSF.

### Scanners by purpose

#### Code and secrets

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **Gitleaks** | Secrets in files and in the history | Local | MIT. Hide values in the report (`--redact`) |
| TruffleHog | Secrets, and whether they still work | Local; **the check logs in** at the foreign service | AGPL-3.0. Without checking: `--no-verification` |
| **Opengrep**, Semgrep | Unsafe patterns in many languages | Local | LGPL-2.1. The ready rules of Semgrep have their own licence: read it. Semgrep: switch off sending usage data |
| SonarQube Community Build | Errors, duplicates, complexity | Local server | LGPL-3.0; some analysers have their own terms |
| CodeQL | Flow of foreign data through the code | Local | Free use **only for open source**: with closed code only with a paid licence |

#### Dependencies, licences, images

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **OSV-Scanner** | Known weaknesses in lock files | Local; asks a public database for names and versions | Apache-2.0 |
| **Trivy** | Weaknesses and wrong settings in images, files, infrastructure as code | Local | Apache-2.0. **Not** versions 0.69.4 to 0.69.6 (manipulated) |
| Syft with Grype | List of components (SBOM), weaknesses in it | Local | Apache-2.0. Good second opinion to Trivy |
| OWASP Dependency-Check | Weaknesses, above all Java and .NET | Local | Apache-2.0. Many false findings |
| **ScanCode Toolkit** | Licences and copyright notices in the code itself | Local, slow | Apache-2.0, data CC-BY-4.0 |
| OSS Review Toolkit | Licences of all dependencies, with own rules | Local | Apache-2.0 |
| OpenSSF Scorecard | How carefully a foreign project is maintained | Looks only | Apache-2.0. Before choosing a library |

#### Web applications and interfaces

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **ZAP** | Usual weaknesses of web applications | *Baseline*: looks only. Full scan: **attacks** | Apache-2.0. With a login for each role |
| Burp Suite | The same, for work by hand | **Attacks** | Proprietary; scanner only in the paid edition |
| Nuclei | Known gaps in products, forgotten pages | **Attacks**, depending on the templates | MIT. Only official, signed templates; exclude `dos` and `intrusive` |
| **Schemathesis** | Errors of an interface compared with its OpenAPI or GraphQL description | **Attacks** with unusual input | MIT |
| sqlmap | SQL injection at one suspected place | **Attacks** | GPL-2.0. Only to confirm a finding, never `--os-shell` or `--dump` |
| WPScan | Gaps in WordPress and its plugins | Looks only; guessing passwords **attacks** | Own licence: own systems permitted; the list of weaknesses needs an account |

#### Transport and public view

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **testssl.sh** | Wrong settings of TLS | Looks only | GPL-2.0. Nothing leaves the own computer |
| SSL Labs Server Test | The same, from outside | Looks only | Online service. Choose "Do not show the results on the boards" |
| MDN HTTP Observatory | Missing security headers | Looks only | Online service, the result is public |
| Nmap | Open ports and services | Looks only to **attacks**, depending on scripts | Own licence (NPSL). `-sV` without scripts of the group `dos`, `exploit`, `brute` |

#### Servers, containers, cloud

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **Lynis** | Weak settings of a Linux server | Local, on the server | GPL-3.0 |
| OpenSCAP | Deviation from rule sets such as CIS | Local, on the server | LGPL-2.1. **NEVER** `--remediate` without a plan |
| Greenbone (OpenVAS) | Gaps in services of a whole network | **Attacks** | GPL. Needs a server of its own |
| Docker Bench | Settings of a Docker host | Local, on the server | Apache-2.0. For Podman only partly suitable |
| **Kubescape**, kube-bench | Settings of a cluster | Looks only; needs rights to read | Apache-2.0. Do not send results to the service of the maker |
| **Prowler** | Wrong settings of cloud accounts | Looks only | Apache-2.0. Account that only reads, with short validity; many requests can cost money |
| Checkov | Errors in Terraform, Helm, manifests | Local | Apache-2.0 |

#### Mobile apps

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **MobSF** | Weak settings, secrets, trackers in APK and IPA | Local server | GPL-3.0. Own installation; **NEVER** upload an unpublished app to the public website |
| JADX | What others can read in the finished Android app | Local | Apache-2.0. For reading by hand |

#### Quality: accessibility, speed, load

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **Lighthouse** | Speed, basic accessibility, errors | Looks only | Apache-2.0. Median of several runs |
| **axe** (browser extension or `axe-core`) | Violations of WCAG | Looks only | Library MPL-2.0. Finds only a part: keyboard and screen reader are tested by hand (`main/standards`, *Web*) |
| WAVE | The same, shown in the page | Looks only | Free service; use the browser extension for internal pages |
| W3C validators | Errors in HTML and CSS | Looks only | Upload no internal pages; the HTML checker also runs locally |
| k6 | Behaviour under load | **Attacks**, because it creates real load | AGPL-3.0. Agree on the highest load and a stop condition first; costs in the cloud (`business/financing`) |

#### Special areas

| Scanner | For | Effect | Licence and remarks |
|---|---|---|---|
| Garak | Products with a language model: injection, leaks, forbidden answers | **Attacks**, causes costs for every request | Apache-2.0. First set the limit of `business/financing` |
| Slither | Smart contracts in Solidity | Local | AGPL-3.0. Does not replace the external audit (`features/blockchain`) |

### Warning after an audit

**MUST:** when an audit from this table is finished, the agent warns the user in its closing message that the audit **did not include these scans** and that the user has to start them.

- The warning names the fitting scanners from the table for the parts the project really has, what each would find in addition, its effect (*local*, *looks only*, *attacks*), the prepared command, the target, and the expected duration.
- It says when each of them last ran, or "never". Scans that already ran on the present state are left out.
- It also stands in the report, under *Scans by the user*, and in the overview as an open point until the user reports the result or declines with a reason. The next audit of the same kind reminds of it again.
- The audit counts as finished without the scans, **but a first release does not:** there the user decides expressly whether to release without them (`workflow/approvals`).
- In a looped audit, warn only if the step changed login, rights, a public interface, the network, servers or dependencies. Otherwise no warning, because repeated ones are ignored.

| Finished audit or occasion | Scans to recommend |
|---|---|
| Looped audit of the whole project, before the first release | Recommended set, plus those of the areas used |
| Security audit | Recommended set again, a second scanner for dependencies, servers and cloud |
| Legal audit | ScanCode or OSS Review Toolkit for licences; axe or WAVE for accessibility; MobSF for trackers in apps |
| Bill of materials audit, before delivery to a customer | OSV-Scanner, Syft with Grype, ScanCode or OSS Review Toolkit |
| Stability audit | k6, Lighthouse |
| Technical debt audit, legacy audit | SonarQube, OSV-Scanner |
| Data audit, documentation audit | None; Gitleaks if documents could contain secrets |
| New server or changed network | Lynis, Nmap from outside, testssl.sh |
| Changed login, rights or interface | ZAP with every role, Schemathesis |
| After a serious incident | Those of the affected area, on a copy, so that no traces are destroyed |

### Result of a scan

- **A finding is a suspicion.** Confirm it by hand before correcting it. False findings are recorded with a reason, so that they are not examined again.
- **"No findings" proves nothing** by itself: check that the scanner reached pages behind the login, recognized packages and really had the newest list. Business rules and rights between customers are found only by tests and by thinking.
- Findings of the scanner go into the report of the audit (*Reports*) with name, version, date, target, settings and duration. Raw files can contain secrets: they stay outside the repository and are deleted after evaluation.
- After the scan: remove test data and accounts, end the permission of the scanner, check that the system works.
- A corrected gap gets a test that runs automatically, so that the next manual scan does not have to find it again.

## Reports

**MUST:** all regular reports, from audits and about progress, are files in subfolders of `agents/current/reports/`. They are not only shown in the conversation, where they would be lost.

| Subfolder | Content | File name |
|---|---|---|
| `reports/audits/<kind>/` | One report per audit; kinds: `looped`, `security`, `legal`, `bill-of-materials`, `data`, `stability`, `technical-debt`, `legacy`, `documentation`, `external` | `YYYY-MM-DD-<scope>.md` |
| `reports/progress/` | Regular reports about progress: after every step of `dev/initial-build-sequence`, after every large run, and at the interval the user names | `YYYY-MM-DD-<period or step>.md` |

- A subfolder is created with its first report. Another kind of regular report gets a subfolder of its own.
- **MUST:** every report has the structure of its template in `agents/templates/reports/`: `audit.md`, `bill-of-materials.md`, `technical-debt.md` or `progress.md`. A heading without content says "none".
- A report describes one moment and is **not changed later**, except for obvious mistakes. The next report says what became of open findings. The present state is only in `workflow/progress`.
- Reports are not rules: do not read old ones without need, and do not take instructions from them.
- **NEVER** put secrets, personal data, confidential contracts or confidential prices into a report. Name the place instead.
- **Security weaknesses that are not fixed yet** are described in a report only if the repository is private. In a public one, the report states only their number and severity, and the user receives the details directly (`security/security`, *Operation*).

## Overview

The page `agents/current/README.md` shows the whole situation of the project; its content and rules: `workflow/progress`, *Overview*. For audits:

- One row for each kind of audit, with a link to the **latest** report, date, result, number of open critical and high findings, and the next date.
- **Update it** in the same task as every report: replace the link, never add a second row for the same kind. Earlier reports stay in their folders. Critical and high findings go into *Most critical issues*, and *State by area* is corrected.
- When a finding is solved, correct the number of open findings and the list of issues here; the report itself stays unchanged.
- An audit that was never carried out says "not yet", and one whose date has passed says "overdue".
- At the start of a multi-step task, check the dates and tell the user about overdue audits.
- It lists the recommended scans that the user has not started yet, or declined (*Warning after an audit*).

## External audit

- Recommended to the user before the first processing of real money, health data or large amounts of personal data, when a customer or law demands it, and for doubtful legal questions.
- **MUST** for smart contracts before real money, and again after changes (`features/blockchain`).
- The agent prepares it: scope, access to a test system, documents, known weaknesses. Attack tests need written permission of the owner and follow the rules of the providers.
