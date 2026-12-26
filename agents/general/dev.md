Rules for the work of developers and agents in the repository. Each section corresponds to a file in `agents/current-project/dev/`.

# Repository branches

Main branch is "master" or "main". The project file names it, the chosen mode and the branching model. If nothing is chosen, ask before creating a branch.

## Options: mode

### Solo or demo development
No long-lived branches. All features go in separate commits to the main branch of the repository. The user makes these commits; a cloud session delivers its work through a short-lived task branch (*Git*, *Cloud sessions*).

### Team or production development
Every change reaches the main branch through a pull request that a person reviews. One of 3 branching models:

- **a) Variants:** the main branch contains the common logic, separate long-lived branches contain different brands, domains or variations of it.
- **b) Releases:** the main branch is the released copy of the software; separate short-lived branches contain particular features, fixes etc.
- **c) Combination** of a and b.

## Rules for variants (models a and c)
- The project file lists which paths belong to a variant. Everything else is common and changes only in the main branch.
- Changes flow from the main branch into the variants, never directly between variants. Files are divided so that these merges cause no conflicts.
- Before a change, check that the current branch is the right one: common logic in a variant branch, or special logic in the main branch, is reported to the user, who decides.
- Consider first whether configuration, a feature switch or a module would be enough. Every long-lived branch costs work permanently.

## Names of task branches
`<yyyymmdd>-<type>-<description>`: the date of creation, a type from *Git*, *Commit messages*, and a short readable description in lowercase with hyphens, for example `20260115-fix-invoice-rounding`. In models a and c, the name of a variant goes in front: `<variant>-<yyyymmdd>-<type>-<description>`. If the environment prescribes a name, use that and mention it.

# Git

The user controls the history. In a **local session** (the user's computer) the agent changes files, and the user does staging, committing and pushing. In a **cloud session** (a temporary copy of the repository that is lost at the end) the agent also commits to its own task branch and opens a pull request.

- **Local session:** work only in the **currently checked-out branch**.
- **Cloud session:** work only in the task branch of the task (*Cloud sessions*).
- If it is unclear which kind of session this is, treat it as local. The project file says how a cloud session is recognized.
- **NEVER** merge, rebase or reset branches, delete or rename them, or switch to or create any branch other than the task branch of a cloud session; never use `git stash`, `git worktree`, `git pull` or `git checkout -- <file>`, nor `git fetch` outside *Cloud sessions*.
- **Before implementing a change, check the branch** (`git branch --show-current`) and `git status`. Uncommitted changes that are not yours belong to the user: do not overwrite or undo them.

## Allowed commands
- Read-only: `git status`, `git diff`, `git log`, `git show`, `git blame`, `git branch --show-current`, `git grep`, `git ls-files`, `git check-ignore`.
- `git rm` for deleting tracked files (*Deleting files*).
- In a cloud session only: the commands listed in *Cloud sessions*.
- Any other git command only when the user explicitly asks for that command.

## Staging and commits
- **NEVER** stage (`git add`, `git mv`), commit, amend, tag or push. The user does all of this manually.
- The only exceptions are the deletion staged by `git rm` (*Deleting files*) and the commits and pushes of a task branch in a cloud session (*Cloud sessions*).
- To rename or move a tracked file: create the new file, then `git rm` the old path (never `git mv`, which stages).
- **NEVER** bypass a hook (`--no-verify`) or suggest it.

## Deleting files
- **Tracked** files: `git rm <path>` (`git rm -r <dir>` for directories), so the deletion is staged together with the removal. Never delete tracked files with plain `rm`.
- **Untracked** files (never committed, `git status` shows `??`): plain `rm`, only for files the agent created itself. Others only after asking, because git cannot restore them.
- **`git rm --cached`** (untracks a file but keeps it on disk): never on the agent's own initiative. Propose it and run it only when the user explicitly instructs it for that file.
- A file with uncommitted changes refuses `git rm`; verify that the content is preserved where it should be (e.g., copied to its new path) before `git rm -f`.

## Cloud sessions
1. **Base branch:** the branch the user names for the task; if none is named, the branch checked out when the session started. If that is already a task branch, the work continues on it (for example after review comments). If the base branch is unclear, ask.
   - A new task branch is created from another task branch only when the user directly says so for this task.
2. **Create the task branch** before the first change, unless the environment has already done it: `git fetch origin <base>`, then `git switch -c <task branch> origin/<base>`, named by *Repository branches*, *Names of task branches*. One task, one task branch; a large run is one task.
3. **Commit** only on the task branch: `git add <paths>` with explicit paths of the task's own changes (never `-A`, never local settings or files with secrets), then `git commit` with a message following *Commit messages*. New commits only: never amend, squash, tag or rewrite history.
4. **Push** only the task branch: `git push -u origin <task branch>`. Never force-push, and never push to the main branch, a long-lived branch or another task branch.
5. **Pull request** at the end of the task, from the task branch into its base branch. Title: the commit summary line of the task. Description: the report at the end of the task (`AGENTS.md`, section 3). Review comments are handled with new commits on the same task branch.
6. **NEVER** merge, approve, close or enable auto-merge on a pull request, or delete a branch. The user merges.

## Commit messages
- In a local session, suggest a message at the end of every task, together with the list of changed files. In a cloud session, use the same form for the agent's own commits.
- Imperative mood, summary line of at most 72 characters, optional body that explains why.
- The summary line starts with exactly one of these prefixes, without a scope:

  | Prefix | Use for |
  |---|---|
  | `feat:` | New or changed functionality (including its tests and docs) |
  | `fix:` | Bug fixes |
  | `refactor:` | Code restructuring without a change in behaviour: renames, moves, package or module reorganization |
  | `docs:` | Documentation only |
  | `config:` | Build, tooling, configuration and repository setup |

  Use no other prefixes and no scopes (e.g. `docs: describe database ownership`, not `docs(data): …`).
- When a task mixes kinds, use the prefix of its main purpose. Better: separate commits.
- End the message with the attribution line the session provides, when there is one.

# Large run

A large run is a long portion of work that the agent plans with the user at the start and then carries out unattended, for example overnight. All questions are asked before the work starts, so the run is not interrupted. The rules are the same in local and cloud sessions, except for commits (*Running*).

## Starting a run
- A run starts when the user writes "Continue build sequence" without naming a step, "large run" or "night session", or gives a task and says it is to run unattended.
- Starting a run starts only its planning. Nothing is implemented before the user approves the plan.

## Planning (the user is present)
1. **State:** read `progress/status`, `dev/initial-build-sequence` when the run continues it, and `git status`.
2. **Scope:** propose what fits into the available time or usage limit: the steps and their numbered substeps in order, each with a short goal, the optional substeps done only if time allows, and what remains for a later run. The scope is always called an estimate, because the agent cannot see the user's remaining usage.
3. **Questions, all at once:** everything the run will need: unclear requirements, the plans that `AGENTS.md` requires, new dependencies, permissions or tools, costs, and every expected conflict with a rule.
4. **Approval:** ask the user to approve the whole list.

## The approval
The approved list is the direct command for every step it names and the approval of every plan and answer in it. It covers nothing else.

## Running (unattended)
- **Substeps end consistent:** after each substep the quick check (`main/qa`) passes, the documentation is updated and the status is recorded. A run that is cut off then leaves finished work and a status the next run can start from.
- **Commits:** in a local session nothing is committed; all substeps stay in the working tree. In a cloud session each finished substep is committed and pushed to the task branch of the run.
- **Unexpected questions:** the run does not stop and does not guess. The affected substep is skipped and recorded with its question, and the run continues with the substeps that do not depend on it. It stops early only when no substep can continue.
- **Repeated failure:** after three different unsuccessful attempts at the same problem, treat it like an unexpected question.
- **Never in a run:** anything that needs an approval not given in the planning.

## End of the run
- The run ends when the approved scope is done. The agent never starts the next step or any other work on its own.
- **Report:** as at the end of every task, and also: what was skipped and why, the questions collected during the run, and a commit message per substep (local session) or the pull request (cloud session).

# Local deployment

How a new computer gets a working copy of the project. The project file is the only home of the commands.

- **Contents:** required programs with versions; steps after cloning; local files that git does not contain; commands to start, stop, test and reset; addresses and test accounts; known problems.
- As few steps as possible, ideally one command. Each step can be repeated without damage.
- Commands are copied from a real, successful run. Say on which systems they were tried.
- Development and production are as similar as possible, with the same database engine and version.
- Local files with settings or secrets have an example file in the repository, are in `.gitignore`, and are **NEVER** printed or committed.
- **At the start of a session** that will run the project, check that the required programs and local files exist. Report what is missing and how to fix it. Do not install programs or change global settings of the user's computer without asking.

# Initial build sequence

Sequence of development steps on initial stage of project evolution when all can be planned in large portions.

- It is a one-time plan for the first complete version. Later work consists of ordinary tasks and is not added to it.
- **Order:** first a plan without code, then a thin version that works from end to end with the riskiest part, then one capability after another, and last the audit, performance and documentation. Security, tests and translations belong to every step, not to the end.
- Each step has a number, a goal, the components it touches, a result that can be checked, and a status. It is small enough to be reviewed.
- **NEVER** start a step, or prepare code for a later one, without a direct command from the user that names it, or an approved large run that contains it. Finishing a step does not authorize the next one.
- At the end of a step, update its status and move open points to the step where they will be solved.
- An audit step reports and does not repair. Corrections are separate tasks.
- After the last step, the file is marked as completed and is no longer used for planning.
