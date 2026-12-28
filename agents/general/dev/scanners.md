# Scanners

Recommended external programs and services that search for weaknesses, and that **only a person starts**. Checks that run by themselves: `dev/automatic-checks`.

## Why only manually

- Many of them **attack**: they send thousands of requests, create records, lock accounts or bring a system down.
- Scanning a foreign system without permission is a crime in many countries.
- Scanners read everything and are a rewarding target themselves: in March 2026 a manipulated version of Trivy stole access data from automatic builds.
- Some send code, addresses or results to a foreign service, or cost money.

## Rules for scans

- An agent **NEVER** starts one of these scanners by itself, and **NEVER** adds one to a hook, CI, a schedule or the dependencies of the project. If the user wants one of them to run automatically, it is approved as a new check (`dev/automatic-checks`) and then listed there, not here. If an audit needs such a program (for example secrets in the git history, or the list of components) and the project has no automatic check for it, the agent asks the user to start the scan and names the area as not examined until the result is there.
- **The agent prepares and evaluates:** it proposes the fitting scanner, writes the exact command with target, limits and expected duration, and reads the result file. **The user starts it.**
- **Permission first:** only own systems, or with written permission of the owner of the foreign system. Cloud, hosting and providers of interfaces have their own rules for tests: check them before.
- **Target is a test environment** with synthetic data that is built like production. Production only for scanners marked *looks only*, at a quiet time and with a backup, and after the user confirmed this very run.
- State the target exactly (address, port, account), with an upper limit for speed and time. Exclude deletion, payment, sending e-mail and logging out. Inform those responsible for operation beforehand.
- **Isolation:** run in a container or virtual machine of its own, without access data of the project, the cloud or the repository, except a test account made for the scan and locked afterwards.
- **Origin:** official source, latest stable version, checksum or signature checked, image fixed by its digest and not by a tag. Update the lists of weaknesses before the scan.
- **NEVER** upload code, apps, internal addresses or results to a public service without approval. Many publish what they receive.
- Licences refer to the state of December 2026: check them before use (`business/legal`, *Licenses*). These are tools that do not become part of the product.
- **Other scanners** than the listed ones need approval like any new tool.

## Kind of effect

| Mark | Meaning |
|---|---|
| **Local** | Reads only files on the own computer |
| **Looks only** | Few harmless requests, nothing is changed |
| **Attacks** | Can change data, cause failure or trigger alarms: **never against production** |

## Recommended set

For most web projects these are sufficient. Start with them before looking at the long list:

1. Gitleaks over the complete git history
2. OSV-Scanner over the lock files
3. Trivy over images and configuration
4. ZAP: first *baseline*, then the full scan with a login in the test environment
5. testssl.sh against the public address
6. Lighthouse and axe for the important pages
7. Lynis on every server

For an app also MobSF.

## Scanners by purpose

### Code and secrets

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **Gitleaks** | Secrets in files and in the history | Local | MIT. Hide values in the report (`--redact`) |
| TruffleHog | Secrets, and whether they still work | Local; **the check logs in** at the foreign service | AGPL-3.0. Without checking: `--no-verification` |
| **Opengrep**, Semgrep | Unsafe patterns in many languages | Local | LGPL-2.1. The ready rules of Semgrep have their own licence: read it. Semgrep: switch off sending usage data |
| SonarQube Community Build | Errors, duplicates, complexity | Local server | LGPL-3.0; some analysers have their own terms |
| CodeQL | Flow of foreign data through the code | Local | Free use **only for open source**: with closed code only with a paid licence |

### Dependencies, licences, images

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **OSV-Scanner** | Known weaknesses in lock files | Local; asks a public database for names and versions | Apache-2.0 |
| **Trivy** | Weaknesses and wrong settings in images, files, infrastructure as code | Local | Apache-2.0. **Not** versions 0.69.4 to 0.69.6 (manipulated) |
| Syft with Grype | List of components (SBOM), weaknesses in it | Local | Apache-2.0. Good second opinion to Trivy |
| OWASP Dependency-Check | Weaknesses, above all Java and .NET | Local | Apache-2.0. Many false findings |
| **ScanCode Toolkit** | Licences and copyright notices in the code itself | Local, slow | Apache-2.0, data CC-BY-4.0 |
| OSS Review Toolkit | Licences of all dependencies, with own rules | Local | Apache-2.0 |
| OpenSSF Scorecard | How carefully a foreign project is maintained | Looks only | Apache-2.0. Before choosing a library |

### Web applications and interfaces

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **ZAP** | Usual weaknesses of web applications | *Baseline*: looks only. Full scan: **attacks** | Apache-2.0. With a login for each role |
| Burp Suite | The same, for work by hand | **Attacks** | Proprietary; scanner only in the paid edition |
| Nuclei | Known gaps in products, forgotten pages | **Attacks**, depending on the templates | MIT. Only official, signed templates; exclude `dos` and `intrusive` |
| **Schemathesis** | Errors of an interface compared with its OpenAPI or GraphQL description | **Attacks** with unusual input | MIT |
| sqlmap | SQL injection at one suspected place | **Attacks** | GPL-2.0. Only to confirm a finding, never `--os-shell` or `--dump` |
| WPScan | Gaps in WordPress and its plugins | Looks only; guessing passwords **attacks** | Own licence: own systems permitted; the list of weaknesses needs an account |

### Transport and public view

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **testssl.sh** | Wrong settings of TLS | Looks only | GPL-2.0. Nothing leaves the own computer |
| SSL Labs Server Test | The same, from outside | Looks only | Online service. Choose "Do not show the results on the boards" |
| MDN HTTP Observatory | Missing security headers | Looks only | Online service, the result is public |
| Nmap | Open ports and services | Looks only to **attacks**, depending on scripts | Own licence (NPSL). `-sV` without scripts of the group `dos`, `exploit`, `brute` |

### Servers, containers, cloud

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **Lynis** | Weak settings of a Linux server | Local, on the server | GPL-3.0 |
| OpenSCAP | Deviation from rule sets such as CIS | Local, on the server | LGPL-2.1. **NEVER** `--remediate` without a plan |
| Greenbone (OpenVAS) | Gaps in services of a whole network | **Attacks** | GPL. Needs a server of its own |
| Docker Bench | Settings of a Docker host | Local, on the server | Apache-2.0. For Podman only partly suitable |
| **Kubescape**, kube-bench | Settings of a cluster | Looks only; needs rights to read | Apache-2.0. Do not send results to the service of the maker |
| **Prowler** | Wrong settings of cloud accounts | Looks only | Apache-2.0. Account that only reads, with short validity; many requests can cost money |
| Checkov | Errors in Terraform, Helm, manifests | Local | Apache-2.0 |

### Mobile apps

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **MobSF** | Weak settings, secrets, trackers in APK and IPA | Local server | GPL-3.0. Own installation; **NEVER** upload an unpublished app to the public website |
| JADX | What others can read in the finished Android app | Local | Apache-2.0. For reading by hand |

### Quality: accessibility, speed, load

| Scanner | Finds | Effect | Licence and remarks |
|---|---|---|---|
| **Lighthouse** | Speed, basic accessibility, errors | Looks only | Apache-2.0. Median of several runs |
| **axe** (browser extension or `axe-core`) | Violations of WCAG | Looks only | Library MPL-2.0. Finds only a part: keyboard and screen reader are tested by hand (`main/accessibility`) |
| WAVE | The same, shown in the page | Looks only | Free service; use the browser extension for internal pages |
| W3C validators | Errors in HTML and CSS | Looks only | Upload no internal pages; the HTML checker also runs locally |
| k6 | Behaviour under load | **Attacks**, because it creates real load | AGPL-3.0. Agree on the highest load and a stop condition first; costs in the cloud (`business/financing`) |

### Special areas

| Scanner | For | Effect | Licence and remarks |
|---|---|---|---|
| Garak | Products with a language model: injection, leaks, forbidden answers | **Attacks**, causes costs for every request | Apache-2.0. First set the limit of `business/financing` |
| Slither | Smart contracts in Solidity | Local | AGPL-3.0. Does not replace the external audit (`features/blockchain`) |

## Warning after an audit

**MUST:** when an audit from this table is finished, the agent warns the user in its closing message that the audit **did not include these scans** and that the user has to start them.

- The warning names the fitting scanners from the table for the parts the project really has, what each would find in addition, its effect (*local*, *looks only*, *attacks*), the prepared command, the target, and the expected duration.
- It says when each of them last ran, or "never". Scans that already ran on the present state are left out.
- It also stands in the report, under *Scans by the user*, and in the overview as an open point until the user reports the result or declines with a reason. The next audit of the same kind reminds of it again.
- The audit counts as finished without the scans, **but a first release does not:** there the user decides expressly whether to release without them (`dev/approvals`).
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

## Result of a scan

- **A finding is a suspicion.** Confirm it by hand before correcting it. False findings are recorded with a reason, so that they are not examined again.
- **"No findings" proves nothing** by itself: check that the scanner reached pages behind the login, recognized packages and really had the newest list. Business rules and rights between customers are found only by tests and by thinking.
- Findings of the scanner go into the report of the audit (`dev/auditing`, *Reports*) with name, version, date, target, settings and duration. Raw files can contain secrets: they stay outside the repository and are deleted after evaluation.
- After the scan: remove test data and accounts, end the permission of the scanner, check that the system works.
- A corrected gap gets a test that runs automatically, so that the next manual scan does not have to find it again.
