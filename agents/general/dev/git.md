# Git

The user controls the history. Who commits depends on the kind of session:

- **Local session** (the user's computer): the agent changes files; the user stages, commits and pushes.
- **Cloud session** (a temporary copy of the repository that is lost at the end): the agent also commits and pushes. In solo mode this goes directly to the main branch, in team mode to its own task branch with a pull request (`dev/repository-branches`, *Options: mode*). If no mode is chosen, ask before the first commit.

**Branches:**

- **Local session:** work only in the **currently checked-out branch**.
- **Cloud session:** work only in the main branch (*Cloud sessions in solo mode*) or in the task branch of the task (*Cloud sessions in team mode*).
- If it is unclear which kind of session this is, treat it as local. The project file says how a cloud session is recognized.
- **NEVER** merge, rebase or reset branches, delete or rename them, or switch to or create any other branch than the one named for the session; never use `git stash`, `git worktree`, `git pull` or `git checkout -- <file>`, nor `git fetch`. The only exceptions are the commands listed for cloud sessions.
- **Before implementing a change, check the branch** (`git branch --show-current`) and `git status`. Uncommitted changes that are not yours belong to the user: do not overwrite or undo them.

## Allowed commands

- Read-only: `git status`, `git diff`, `git log`, `git show`, `git blame`, `git branch --show-current`, `git grep`, `git ls-files`, `git check-ignore`.
- `git rm` for deleting tracked files (*Deleting files*).
- `git config core.hooksPath <folder>` and `git config --get core.hooksPath`, under the conditions in `dev/automatic-checks`, *Pre-commit hook*.
- In a cloud session only: the commands listed in the section for its mode.
- Any other git command only when the user explicitly asks for that command.

## Staging and commits

- **NEVER** stage (`git add`, `git mv`), commit, amend, tag or push. The user does all of this manually.
- The only exceptions are the deletion staged by `git rm` (*Deleting files*) and the commits and pushes of a cloud session.
- To rename or move a tracked file: create the new file, then `git rm` the old path (never `git mv`, which stages).
- **NEVER** bypass a hook (`--no-verify`) or suggest it.

## Deleting files

- **Tracked** files: `git rm <path>` (`git rm -r <dir>` for directories), so the deletion is staged together with the removal. Never delete tracked files with plain `rm`.
- **Untracked** files (never committed, `git status` shows `??`): plain `rm`, only for files the agent created itself. Others only after asking, because git cannot restore them.
- **`git rm --cached`** (untracks a file but keeps it on disk): never on the agent's own initiative. Propose it and run it only when the user explicitly instructs it for that file.
- A file with uncommitted changes refuses `git rm`; verify that the content is preserved where it should be (e.g., copied to its new path) before `git rm -f`.

## Files that git ignores

**MUST:** the complete list is in **one place only: `.gitignore` in the root of the project.** It is not repeated in rule files, and there are no further `.gitignore` files in subfolders, because then nobody sees at a glance what is excluded. A file that a tool creates in a subfolder is moved into the list in the root.

- It exists **before the first commit,** because a file that was committed once stays in the history. The blueprints bring a ready `.gitignore` with them. If the project already has one, add the missing lines.
- It is divided into groups with a comment. Groups for technologies the project does not use may be removed; the first three always stay:

| Group | Examples |
|---|---|
| Environment and local settings | `.env`, `local.properties` |
| Keys, certificates, signing | `*.pem`, `*.p12`, `*.jks`, private SSH keys |
| Access data of programs and cloud services | `credentials.json`, `*.tfstate` |
| Development environments and editors | `.idea/`, `.vscode/` |
| Operating system | `.DS_Store` |
| Dependencies, build results, caches | `node_modules/`, `build/` |
| Data and traces of running programs | `*.log`, `*.sqlite`, `*.dump` |

**Rules**

- **Everything that may contain secrets is excluded by default.** A harmless file that belongs in git is allowed by a line of its own after the group, with a reason: `!.env.testing` (public values only, `environment/environment`), `!tests/fixtures/ca.crt` (a certificate made only for tests). **NEVER** allow a whole type again, such as `!*.pem`, and never a private key of a real system.
- **Always in git:** `.gitignore` itself, `.env.example`, lock files, the build wrapper (`gradlew`, `gradle-wrapper.jar`), `gradle.properties` without secrets, database migrations, shared rules for formatting (`.editorconfig`).
- **Settings of an editor** are not shared, because they contain paths and habits of one person. What everybody needs belongs in `.editorconfig` and in the build. If the team wants to share single files, write `.vscode/*` instead of `.vscode/` and then `!.vscode/extensions.json`: git cannot allow a file again whose folder is excluded.
- Names such as `build/`, `vendor/`, `tmp/` or `logs/` apply at every level. If the source code has a folder of this name, exclude only the exact place: `/build/`.
- Ignoring is no protection: the file still lies on the disk and can get into images, archives and backups. Container images need their own list (`environment/containers`).
- Personal habits of one developer belong in their global ignore file (`core.excludesFile`), not in the project.

**Checking**

- `git check-ignore -v <file>` shows which line excludes a file. `git ls-files -ci --exclude-standard` lists files that are tracked although they should be ignored; it must be empty, and an automatic check proves it (`dev/automatic-checks`).
- **NEVER** use `git add -f` for an ignored file. If it really belongs in git, change `.gitignore`.
- `.gitignore` has no effect on files already tracked: propose `git rm --cached` (*Deleting files*).
- **A secret that was committed** counts as known to others, even if the commit is deleted: tell the user at once, who revokes and replaces it (`security/security`). Cleaning the history comes afterwards and only by the user.
- A new tool, language or service brings its own local files: extend `.gitignore` in the same task.

## Cloud sessions in solo mode

1. **Start:** if another branch is checked out, `git switch <main branch>`. Then `git fetch origin <main branch>` and `git merge --ff-only origin/<main branch>`. If this fails, ask.
2. **Commit** in separate commits, one per feature or topic: `git add <paths>` with explicit paths of the task's own changes (never `-A`, never local settings or files with secrets), then `git commit` with a message following *Commit messages*. New commits only: never amend, squash, tag or rewrite history.
3. **Check before pushing:** the quick check (`main/qa`) passes, because nobody reviews the change before it reaches the main branch. If it fails or cannot run, do not push without asking.
4. **Push:** `git push origin <main branch>`. Never force-push. If the push is rejected because the main branch has new commits, run `git fetch origin <main branch>` and `git merge --no-edit origin/<main branch>`, repeat the check and push again. If the merge has conflicts, run `git merge --abort` and ask.
5. **No branch and no pull request,** unless the user asks for one. If the environment or the hosting platform does not permit pushing to the main branch, tell the user and work as in *Cloud sessions in team mode*.

## Cloud sessions in team mode

1. **Base branch:** the branch the user names for the task; if none is named, the branch checked out when the session started. If that is already a task branch, the work continues on it (for example after review comments). If the base branch is unclear, ask.
   - A new task branch is created from another task branch only when the user directly says so for this task (for example because its pull request is not reviewed yet), never because a task branch happens to be checked out.
2. **Create the task branch** before the first change, unless the environment has already done it: `git fetch origin <base>`, then `git switch -c <task branch> origin/<base>`, named by `dev/repository-branches`, *Names of task branches*. One task, one task branch; a large run (`dev/large-run`) is one task.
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
