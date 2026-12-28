# Release

- **NEVER** release, deploy, publish or change a version number unless the user asks for it. Only for development and testing in the cloud can the user permit automatic deployment once (`deployment/cloud`).

## Versions

- Versions follow Semantic Versioning unless the platform requires something else.
- `CHANGELOG.md` in the format of *Keep a Changelog*: every change visible to users gets an entry in the same task, in words users understand.

## Before a release

- The applicable checklists of `main/standards` are complete. Before the first release, all regular audits are done, and before every release the bill of materials audit (`dev/auditing`).
- Before a release: all checks pass on exactly the released commit, dependencies and licences are scanned, and every finding is decided by the user.
- The released artifact is the one that was tested, not built again.
- Commit, build and artifact are connected and can be traced. Artifacts are signed (`main/infrastructure`, *Supply chain*).
- Every release has a written way back. Database changes are compatible with the previous version, so that going back is possible (`data/sql`).

## Delivery

- **In small steps:** a new version goes first to a small group (region, customer group, percentage), is compared with goals (`deployment/monitoring`), and is then extended or taken back. For small systems, switching between two installations is sufficient.
- **Feature switches** separate delivery from activation. Each has an owner, an end date and a safe value if the service fails. They are decided on the server.
- After a deployment, check that the system works and report the result.

## Keys and accounts

- Signing keys and store accounts belong to the user. **NEVER** read, create or change them.
