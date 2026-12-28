Rules for `agents/current-project/progress/`. It lets a new session continue the work without the memory of the previous one. Small independent tasks do not need it. A team that uses an issue tracker names it in the project file and does not keep a second list here.

# Status

One file, `progress/status`, with the present state only.

- Read it at the start of a multi-step task. Update it at the end, and after every finished step of a long one.
- **Contents:** current stage; finished; in progress; next step; open problems; open questions to the user; what the user must do.
- At most about one page. Remove what is settled; git keeps the history.
- Honest: known defects, missed goals and unchecked parts are listed as such.
- The status of the steps of the first version is only in `dev/initial-build-sequence`; link to it.
- Other files in this folder only for a large task whose notes would not fit, one per task. They are deleted when it is finished, after lasting knowledge has moved to its topic.
- Regular reports about progress are separate files that keep the history: `dev/auditing`, *Reports*.
- If the file contradicts the code or git, believe the code and correct the file.
