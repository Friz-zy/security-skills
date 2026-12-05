# Git Dependencies

Use for Git/VCS dependency changes and submodules.

- Verify the expected repository and pin a full immutable commit. Branches, `latest`, and movable tags do not establish immutable source contents.
- Review URL, commit, nested submodule, and transport changes as dependency changes. Do not fetch unrelated submodules or forward host SSH-agent access.
- A new Git dependency is not automatically a new trust-root approval gate. Adding a package registry/signing key or expanding credentials is separate.