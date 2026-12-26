# Release

- **NEVER** release, deploy, publish or change a version number unless the user asks for it.
- Versions follow Semantic Versioning unless the platform requires something else.
- `CHANGELOG.md` in the format of *Keep a Changelog*: every change visible to users gets an entry in the same task, in words users understand.
- Before a release: all checks pass on exactly the released commit, dependencies and licences are scanned, and every finding is decided by the user.
- The released artifact is the one that was tested, not built again.
- Every release has a written way back. Database changes are compatible with the previous version, so that going back is possible (`data`).
- Signing keys and store accounts belong to the user. **NEVER** read, create or change them.
- After a deployment, check that the system works and report the result.
