# Release

- **NEVER** release, deploy, publish or change a version number unless the user asks for it. How a permitted release is built and delivered, including delivery in small steps and the way back: `deployment/ci-cd`.

## Versions

- Versions follow Semantic Versioning unless the platform requires something else.
- `CHANGELOG.md` in the format of *Keep a Changelog*: every change visible to users gets an entry in the same task, in words users understand.

## Before a release

- The applicable checklists of `main/standards` are complete. Before the first release, all regular audits are done, and before every release the bill of materials audit (`dev/auditing`).
- Before a release: all checks pass on exactly the released commit, dependencies and licences are scanned, and every finding is decided by the user.
- Every release has a written and tried way back (`deployment/ci-cd`, *Delivery to production*).

## Keys and accounts

- Signing keys and store accounts belong to the user. **NEVER** read, create or change them.
