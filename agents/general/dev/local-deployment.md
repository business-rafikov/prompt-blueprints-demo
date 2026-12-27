# Local deployment

How a new computer gets a working copy of the project. The project file is the only home of the commands.

- **Contents:** required programs with versions; steps after cloning; local files that git does not contain; commands to start, stop, test and reset; addresses and test accounts; known problems.
- As few steps as possible, ideally one command. Each step can be repeated without damage.
- Commands are copied from a real, successful run. Say on which systems they were tried.
- Development and production are as similar as possible, with the same database engine and version.
- **MUST:** containers run in Podman if possible (`main/containers`).
- Local files with settings or secrets have an example file in the repository, are in `.gitignore`, and are **NEVER** printed or committed.
- **At the start of a session** that will run the project, check that the required programs and local files exist. Report what is missing and how to fix it. Do not install programs or change global settings of the user's computer without asking.
