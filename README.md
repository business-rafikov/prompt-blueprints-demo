# Prompt blueprints

Ready-made instructions for AI agents that develop software. You copy them into a repository, answer a few questions, and the agent works by clear rules for quality, security, speed, law, costs and documentation.

They are plain Markdown files, independent of the product, the programming language and the provider of the AI system. The repository contains no software.

## For which projects

The rules are written for **really large projects**: several components, many users, years of operation. A typical demo or small tool uses the same files with a much simpler configuration, without CI and with few documents. The comparison is in [Size of the project](agents/general/business/product.md#size-of-the-project).

## How to start

1. Copy `AGENTS.md` and the folder `agents/` into the root of your repository, and add the content of [`.gitignore`](.gitignore) to yours.
2. If your AI tool does not read `AGENTS.md` by itself, create the file it expects with one sentence: "Read and follow `AGENTS.md`."
3. Tell the agent: *"Read `AGENTS.md` and set up the project."* It asks about the product, the size, the way of working, the budget and the time zone, and writes the answers into `agents/current/`.
4. Check these files. They now belong to your project.
5. Give the agent its first task. For large tasks, it sends a plan with questions first and waits for your approval.

**Later:** to use a newer version of the blueprints, replace `AGENTS.md`, `agents/general/` and `agents/templates/`, and keep `agents/current/`.

## How it is built

| Place | Content | Who changes it |
|---|---|---|
| [`AGENTS.md`](AGENTS.md) | Entry point: how the rules work, and an index that says when to read which file | You |
| [`agents/general/`](agents/general) | Rules for any project | You |
| [`agents/templates/`](agents/templates) | Blank forms for the documents of a project | You |
| [`agents/current/`](agents/current) | Everything about your project: facts, decisions, reports, own rules | The agent writes facts and reports; new rules only after your confirmation |

The agent does not read everything. It reads `AGENTS.md`, then only the files that fit the task.

**The same topic has the same path everywhere.** Example `qa/qa`:

| File | Says |
|---|---|
| `agents/general/qa/qa.md` | "One command starts each check" |
| `agents/templates/qa/qa.md` | "Quick check: `<command>`" |
| `agents/current/qa/qa.md` | "Quick check: `npm run check`" (created in your project) |

**If a general rule does not fit,** tell the agent. After your confirmation it writes the new rule into `agents/current/` and records what it replaces and why. The general files stay unchanged, so that they can be updated. Details: [overrides](agents/general/workflow/overrides.md).

## The most important files

| Subject | Files |
|---|---|
| **Working with the agent** | [Planning and questions](agents/general/dev/planning.md), [approvals](agents/general/dev/approvals.md), [git](agents/general/dev/git.md), [working alone or in a team](agents/general/dev/repository-branches.md), [long work without you](agents/general/dev/large-run.md) |
| **Quality** | [Tests and checks](agents/general/qa/qa.md), [official standards](agents/general/qa/standards.md), [audits](agents/general/dev/auditing.md), [scanners you start yourself](agents/general/dev/scanners.md), [code in general](agents/general/coding/general-rules.md), [typical mistakes of generated code](agents/general/coding/generated-code.md) |
| **Security and personal data** | [Security](agents/general/security/security.md), [privacy](agents/general/security/privacy.md), [data protection laws](agents/general/security/data-protection.md), [account and consent](agents/general/security/personal-data.md), [containers](agents/general/environment/containers.md) |
| **Law and money** | [Licences and media formats](agents/general/business/legal.md), [limits of costs](agents/general/business/financing.md) |
| **Building the product** | [Architecture](agents/general/main/architecture.md), [interfaces between systems](agents/general/main/api.md), [AI in the product](agents/general/main/ai.md), [data](agents/general/data/general-rules.md), [transactions](agents/general/data/transactions.md) |
| **What users see** | [User interface](agents/general/main/ui.md), [accessibility](agents/general/main/accessibility.md), [performance](agents/general/main/performance.md), [languages](agents/general/main/i18n-l10n.md), [mobile apps](agents/general/main/mobile.md), [search engines](agents/general/features/seo.md) |
| **Operation** | [Environments](agents/general/environment/environment.md), [cloud](agents/general/deployment/cloud.md), [pipelines](agents/general/deployment/ci-cd.md), [monitoring](agents/general/deployment/monitoring.md), [maintenance](agents/general/workflow/maintenance.md) |

Besides these, there are rules for [languages, frameworks and libraries](agents/general/coding), [storage systems](agents/general/data) and [special subjects](agents/general/features) such as payments, accounting, medicine, maps and gambling. The complete index is in [`AGENTS.md`](AGENTS.md).

## What always needs your approval

New dependencies and services, everything that costs money, sending data or code to others, deleting data, releases, weakening checks, and changes to the rules themselves. The list is in [`AGENTS.md`](AGENTS.md), section 3.

## Limits

- The files are instructions, not a technical barrier. Agents can make mistakes: read the results, and protect the main branch and your access data.
- Statements about law are a starting point for clarification, not legal advice. Facts with a date, such as versions, laws and prices, become outdated and are checked before use.

## Licence

All rights reserved, see [LICENSE](LICENSE). Copying the files into a project as described above needs the permission of the owner of this repository.
