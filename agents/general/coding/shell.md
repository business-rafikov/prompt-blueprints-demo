# Shell

Scripts in Bash and `sh`, on Ubuntu and in containers. **MUST:** follow the [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html), pass [ShellCheck](https://www.shellcheck.net/) without findings and be formatted with `shfmt`. A `sh` script also follows POSIX.

## When to use it

- Only for short scripts that mainly start other programs. More than about 100 lines, data structures, calculations, JSON processing or complicated error handling: Python or the language of the project.
- Several commands with the same purpose belong in the project's one command interface, not into scattered scripts.

## Which shell

- `#!/bin/bash` for scripts on Ubuntu. On Ubuntu `/bin/sh` is **dash**, not Bash: arrays, `[[ ]]`, `source` and `<( )` fail there.
- `#!/bin/sh` only where Bash is missing (Alpine, slim images), and then only with POSIX features, tested with `dash`.
- Minimal images have no shell at all: no script as entry point there. In a `Containerfile`, `RUN` uses `sh`; if Bash is needed, set `SHELL ["/bin/bash", "-o", "pipefail", "-c"]`.
- Start scripts of containers end with `exec "$@"`, so that the program receives the stop signal.

## Frame of every script

```bash
#!/bin/bash
# Says in one or two sentences what the script does and how it is called.
set -euo pipefail
umask 077

err() { printf '%s\n' "$*" >&2; }

main() {
  if (($# != 1)); then
    err "Usage: ${0##*/} <folder>"
    return 2
  fi
  local folder=$1
  if [[ ! -d ${folder} ]]; then
    err "Not a folder: ${folder}"
    return 1
  fi
  folder=$(realpath -- "${folder}") # A leading - can no longer become an option

  work_dir=$(mktemp -d)
  trap 'rm -rf -- "${work_dir}"' EXIT

  find "${folder}" -type f -name '*.txt' -print0 >"${work_dir}/list"
  local count=0 file
  while IFS= read -r -d '' file; do
    printf 'Found: %q\n' "${file}"
    count=$((count + 1))
  done <"${work_dir}/list"
  printf 'Files: %d\n' "${count}"
}

main "$@"
```

- **`set -e` is not a safety net.** It is ignored inside `if`, `while`, `&&`, `||` and `!`, also for everything in a function called there. Check important commands explicitly.
- `local x=$(command)` hides the failure of the command: declare first, then assign.
- `((count++))` returns an error when the value was 0 and ends the script: use `count=$((count + 1))`.
- Results go to standard output, messages to standard error. Exit codes: 0 success, 1 failure, 2 wrong call; documented if there are more.

## Quoting and input

- Quote every variable and command substitution: `"${var}"`, `"$(command)"`, `"$@"`. Lists of arguments are arrays: `args=(--name "$name")`, then `program "${args[@]}"`.
- **NEVER** use `eval`, `bash -c`, `sh -c`, `ssh host "…"`, `xargs sh -c` or `find -exec sh -c` with foreign text inside the command. Pass it as an argument: `sh -c '… "$1"' _ "$value"`.
- **Foreign text in calculations is executed too:** `(( ))`, `$(( ))`, `[[ $x -eq 1 ]]`, `test -v` and array indexes evaluate it. Check with `[[ $x =~ ^[0-9]+$ ]]` first.
- Foreign values are checked against what is allowed (pattern, list, length), and `--` stands before them, so that `-rf` cannot become an option. Wildcards are written as `./*`.
- `printf '%s\n' "$x"` instead of `echo "$x"`. Foreign text is never the format of `printf`.
- File names can contain spaces and line breaks: `find … -print0` with `read -r -d ''` or `xargs -0`. Do not evaluate the output of `ls`.
- JSON, YAML and XML are read and written with a parser (`jq`), not with `sed`, `grep` or joined text: `jq -n --arg name "$name" '{name: $name}'`.
- No `source` of files that others can write, and none for configuration with foreign content: it executes them.

## Files

- Temporary files only with `mktemp`, removed by `trap … EXIT`. **NEVER** fixed names in `/tmp`: another user can prepare a link there.
- Before deleting: `rm -rf -- "${dir:?}/cache"` stops if the variable is empty. **NEVER** delete a path from outside without checking that it lies inside the intended folder (`realpath`).
- Write to a temporary file in the target folder, then `mv`, so that nobody sees half a file.
- Set rights deliberately (`umask 077`, `install -m 0640`), never `chmod 777`.
- Checking first and acting later leaves a gap for others. Use operations that do both at once: `mkdir` as a lock, `ln`, `set -o noclobber`.
- Only one run at a time where needed: `exec 9>"$lock_file"; flock -n 9 || exit 1`.

## Rights and environment

- **NEVER** set SUID or SGID on a script.
- A script does not call `sudo` inside unless it is its purpose, and never asks for a password. Run single commands with `sudo`, not the whole script.
- **`sudoers`:** complete paths and fixed arguments, no wildcards in arguments, edited with `visudo`, in a file of its own under `/etc/sudoers.d/` (`0440`). No program that can start a shell (editors, `less`, `find`, `tar`, interpreters). A script allowed there, its folder and everything it calls can be changed only by `root`.
- Scripts run by `root`, `cron` or systemd set `PATH=/usr/sbin:/usr/bin:/sbin:/bin` themselves and do not rely on the caller's environment. `.` is never in `PATH`.
- Prefer a systemd service with a timer to `cron`: own user, restrictions (`main/operating-system`, *Hardening*), log, no overlapping runs.

## Secrets

- **NEVER** as an argument: others see it in `ps`, and it stays in the history. Use a file with rights `0600`, standard input, or systemd credentials: `curl --config -`, `--password-stdin`, `mysql --defaults-extra-file=…`.
- No `set -x` where secrets occur. No secrets in messages or temporary files that remain.

## Downloads and packages

- **NEVER** `curl … | sh`. Download to a file, compare with a known checksum (`sha256sum --check`) or signature, then use it.
- `curl --fail --silent --show-error --location --proto '=https' --tlsv1.2 --max-time 60 --retry 3`. Never `--insecure`.
- In scripts `apt-get`, not `apt`, whose output is not stable: `DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends …`. Sources: `main/operating-system`, *Packages and libraries*.
- No `apt-key`, `which` (use `command -v`), backticks, `egrep`, `fgrep`, `ifconfig` or `netstat`: outdated.

## Behaviour

- A script can be run again without damage. Scripts that change data follow `coding/general-rules`, *Commands that change data*.
- Every wait has an end: `timeout 30 program`.
- `--help` explains the call. Unknown options are an error.

## Checks

- `shellcheck --enable=all --severity=style`, `shfmt -i 2 -d`, `bash -n` in the pre-commit hook and CI. An exception names the rule and the reason: `# shellcheck disable=SC2034  # read by the sourced file`.
- Scripts with logic have tests (for example Bats): missing arguments, spaces and leading `-` in names, empty input, failure in the middle, second run.
- Workflow files of CI contain shell too: foreign values such as titles of pull requests reach it only through environment variables, never by insertion into the text of the command.
