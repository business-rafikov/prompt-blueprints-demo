# Automatic checks

Text can only ask an agent or a person to follow a rule. A program can enforce it. Therefore the most important prohibitions, and every rule that a program can test reliably, get an automatic check.

## Levels

| Level | Runs | Suitable for | Limit |
|---|---|---|---|
| Hook of the agent's tool | Before or after an action of the agent | Forbidden commands, protected files | Works only in that tool; its setup differs between tools |
| Pre-commit hook | Before every commit | Secrets, format, forbidden files and texts; under about 30 seconds | Must be enabled in every copy of the repository and can be bypassed |
| Quick check (`main/qa`) | After every change | Static analysis, unit tests, project rules | Depends on somebody running it |
| CI (`deployment/ci-cd`) | On every pull request | Everything above again, plus slow checks | Finds problems late |
| Protected branch on the hosting platform | On push and merge | No force-push and no deletion; in team mode also no direct push, required review and passed CI | Set by the user |

Put a check at the earliest level that can carry it, and repeat it in CI, because only CI and the protected branch cannot be skipped on a developer's computer.

## What to check first

1. No secrets or key files in the repository. No tracked file that `.gitignore` excludes, and no `.gitignore` in subfolders (`dev/git`, *Files that git ignores*).
2. No rewriting of the main branch's history; in team mode also no direct push to it.
3. No dependency with a forbidden or unknown licence (`business/legal`, *Licenses*).
4. No known serious vulnerability in dependencies and container images; no forbidden settings in container files (`environment/containers`).
5. Format, types, static analysis, tests, and use of deprecated features.
6. No change of `AGENTS.md` or `agents/general/` without confirmation: CI marks such pull requests for the user.
7. **Structure of the rules:** each file in `agents/current/` has its general counterpart or a reason to have none, and contains no placeholder `<…>` from a template; every topic that is referred to exists; no general area exists both as a file and as a folder; every override names an existing rule.
8. Rules from `coding` and of the project itself, for example depth of nesting, names of booleans or "no floating point for money". Where the linter has no such rule, write one for it or a small test.

## Rules

- When the first code is written, propose at least items 1 to 5 to the user. New tools and services need approval. Scanners listed in `dev/auditing`, *Manual scanners*, are not started automatically without it.
- The project file lists every check, the rule it enforces, its level and its command. The rule itself stays in its topic, which names the check.
- State which rules no program can check. They are checked by reading, in the end-of-task review and in audits (`dev/auditing`).
- Checks for deprecated and abandoned dependencies run regularly, not only after changes, because a package can become outdated without a change of ours.
- The same command runs on every level. A check is not written twice.
- Messages say what is wrong, where, and which topic holds the rule. They **NEVER** show the value of a secret.
- **NEVER** bypass, disable or weaken a check, or add to its exceptions, without the user's approval (`workflow/approvals`). An exception is as narrow as possible and has a reason.
- A new check is tried once with a deliberate violation, so that it is known to work.
- A check that often reports false problems is corrected or removed with the user's agreement, because people learn to ignore it.

## Pre-commit hook

- The hook is a script in the repository. It is enabled per copy with `git config core.hooksPath <folder>`; this is the only git setting an agent may change.
- At the start of a session that will change files, check that it is enabled (`git config --get core.hooksPath`). In a local session, propose enabling it and do so on the user's yes. In a cloud session, enable it without asking, at the latest before the first commit.
- It checks what is about to be committed. If it checks the whole working tree instead, its message says so, because unrelated files can then cause a failure.
