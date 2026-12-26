# Repository branches

Main branch is "master" or "main".

## Rules for solo/demo development

No branches. All features go in separate commits to main branch of repository.

## Rules for team/production development

3 branching models are possible: a) main branch contains common logic, separate branches contain different brands/domains/variations of common logic; b) main branch is the released copy of software; separate branches contain particular features, fixes etc; c) combination of A and B.  

# Git

- **Local session:** work only in the **currently checked-out branch**.
- **Cloud session:** work only in the task branch of the task (*Cloud sessions*).
- **NEVER** merge, rebase or reset branches, delete or rename them, or switch to or create any branch other than the
  task branch of a cloud session; never use `git stash`, `git worktree`, `git pull` or `git checkout -- <file>`, nor
  `git fetch` outside *Cloud sessions*.

- **Before implementing a change, check the branch** (`git branch --show-current`; in a cloud session, the base
  branch of the task):
    - common functionality (anything outside the domain-owned paths in `main/branches.md`) while on a domain branch →
      tell the user before proceeding;

## Allowed commands
- Read-only: `git status`, `git diff`, `git log`, `git show`, `git blame`, `git branch --show-current`, `git grep`,
  `git ls-files`, `git check-ignore`.
- `git rm` for deleting tracked files (*Deleting files*).
- `git config core.hooksPath src/tools/git-hooks`, under the conditions in *Pre-commit hook*; `git config
  --get core.hooksPath` is read-only and part of the session check.
- In a cloud session only: the commands listed in *Cloud sessions*.
- Any other git command only when the user explicitly asks for that command.

## Staging and commits
- **NEVER** stage (`git add`, `git mv`), commit, amend, tag or push. The user does all of this manually.
- The only exceptions are the deletion staged by `git rm` (*Deleting files*) and the commits and pushes of a task
  branch in a cloud session (*Cloud sessions*).
- To rename or move a tracked file: create the new file, then `git rm` the old path (never `git mv`, which stages).

## Deleting files
- **Tracked** files: `git rm <path>` (`git rm -r <dir>` for directories), so the deletion is staged together with
  the removal. Never delete tracked files with plain `rm`.
- **Untracked** files (never committed, `git status` shows `??`): plain `rm`.
- **`git rm --cached`** (untracks a file but keeps it on disk): never on Claude Code's own initiative. Propose it and
  ask the user; run it only when the user explicitly instructs it for that file.
- A file with uncommitted changes refuses `git rm`; verify that the content is preserved where it should be (e.g.,
  copied to its new path) before `git rm -f`.

## Cloud sessions (MUST)
Approved by the user on 2026-12-23 (`main/approvals.md`).
1. **Base branch:** the `master` or domain branch the user names for the task; if none is named, the branch checked
   out when the session started, if it is `master` or a domain branch. If the checked-out branch is already a task
   branch, the work continues on it (for example after review comments). If the base branch is unclear, ask.
   - **Task branch as the base:** only when the user directly says, for this task, that the new task branch is
     created from a named task branch (for example because its pull request is not reviewed yet). Never on Claude
     Code's own initiative, and never because a task branch happens to be checked out.
2. **Create the task branch** at the start of the task, before the first change: bring the base branch up to date
   (`git fetch origin <base>`), then `git switch -c <task branch> origin/<base>`, named by `main/branches.md`,
   *Branch names*. One task, one task branch; a large run (`dev/large-run.md`) is one task.
3. **Commit** only on the task branch: `git add <paths>` with explicit paths of the task's own changes (never `-A`,
   never local or untracked files such as `domain.defaults.properties`, `local.properties` or `keystore.properties`),
   then `git commit` with a message following *Commit messages*; in a large run, one commit per finished substep is
   allowed. New commits only: never amend, squash, tag or rewrite history. `git mv` stays forbidden (*Staging and
   commits*).
4. **Push** only the task branch: `git push -u origin <task branch>`. Never force-push, and never push to `master`,
   a domain branch or another task branch.
5. **Pull request** at the end of the task: open it from the task branch into its base branch (for a task branch
   created from a task branch, that task branch, never `master` or a domain branch), and leave it for the
   user's review. Title: the commit summary line of the task. Description: the end-of-task summary (CLAUDE.md §5),
   including the checks that ran and their results, the checks that could not run, and everything the user must do
   manually. Review comments are handled with new commits on the same task branch.
6. **NEVER** merge, approve, close or enable auto-merge on a pull request, merge any branch, or delete a branch. The
   user merges.

## Commit messages (suggested at the end of every task)
- At the end of every task, list the changed files and suggest a commit message: imperative mood, summary line of at
  most 72 characters, optional body.
- The summary line starts with exactly one of these prefixes, without a scope:

  | Prefix | Use for |
    |---|---|
  | `feat:` | New or changed functionality (including its tests and docs) |
  | `fix:` | Bug fixes |
  | `refactor:` | Code restructuring without a change in behaviour: renames, moves, package or module reorganization |
  | `docs:` | Documentation only |
  | `config:` | Build, tooling, configuration and repository setup |

  Use no other prefixes and no scopes (e.g. `docs: describe database ownership`, not `docs(data): …`).
- When a task mixes kinds, use the prefix of its main purpose.
- End the message with the attribution line the session provides, when there is one.
- In a cloud session the same message is used for Claude Code's own commits (*Cloud sessions*).


# Large run

A large run is a long portion of work that agent plans with the user at the start and then carries out
unattended, for example overnight. All questions are asked before the work starts, so the run is not interrupted.
The rules are the same in local and cloud sessions (`dev/git.md`, *Sessions*), except for commits (*Running*).

## Starting a run
- A run starts when the user writes "Continue build sequence" without naming a step, "large run" or "night session",
  or gives a task and says it is to run unattended.
- Starting a run starts only its planning. Nothing is implemented before the user approves the plan.

## Planning (the user is present)
1. **State:** read the current state: `dev/build-sequence.md` (step status and carry-over items) when the run
   continues the build sequence, and `git status`.
2. **Scope:** propose what fits into one 5-hour usage window: the steps and their numbered substeps in order, each
   with a short goal, the optional substeps done only if time allows, and what remains for a later run. The scope is
   always called an estimate: Claude Code cannot see the user's usage. When the user says that part of the window is
   already used, the scope is reduced accordingly.
3. **Questions, all at once:** ask in one batch everything the run will need: unclear requirements, the plans that
   AGENT.md requires, new dependencies, permissions or tools, and every expected
   conflict with a MUST or NEVER rule. Instrumented tests are not asked about (`dev/testing.md`); they run only when
   the user includes them in the request.
4. **Approval:** ask the user to approve the whole list.

## The approval
The approved list is the direct command for every step and phase of the build sequence it names
(`dev/build-sequence.md`, *Rules*) and the approval of every plan and every answer in it. It covers nothing else.

## Running (unattended)
- **Substeps end consistent:** after each substep the quick check (CLAUDE.md §4) passes, the documentation and
  translations are updated, and the step status in `dev/build-sequence.md` is recorded. A run cut off by the usage
  limit then leaves finished work and a status the next run can start from.
- **Commits:** in a local session nothing is committed (`dev/git.md`, *Staging and commits*); all substeps stay in the
  working tree. In a cloud session each finished substep may be committed and pushed to the run's task branch
  (`dev/git.md`, *Cloud sessions*).
- **Unexpected questions:** the run does not stop and does not guess. The affected substep is skipped and recorded
  with its question, and the run continues with the substeps that do not depend on it. It stops early only when no
  substep can continue. Questions on legal, privacy, calculation or data-deletion behaviour are never guessed
  (CLAUDE.md §5).
- **Never in a run:** anything that needs an approval not given in the planning: new dependencies, permissions, gate
  exceptions, release builds, instrumented tests the user did not request, or a database version change.

## End of the run
- The run ends when the approved scope is done. Claude Code never starts the next step, substep or any other work
  on its own.
- **Report:** what was done, what was skipped and why, the questions collected during the run, what the user must do
  manually, the changed files, and a suggested commit message per substep (local session) or the pull request (cloud
  session, `dev/git.md`, *Cloud sessions*).

# Local deployment

# Initial build sequence

Sequence of development steps on initial stage of project evolution when all can be planned in large portions.
