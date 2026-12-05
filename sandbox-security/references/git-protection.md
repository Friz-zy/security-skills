# Protect Existing Git Metadata

Omit `.git` when the workload does not need it. Otherwise mount it read-only, including files pointing to worktree/submodule metadata and their resolved metadata directories. Do not expose a writable alias.

For an ordinary repository whose `.git` is directly inside its root, replace the workspace mount with these arguments when write access is needed:

```sh
--mount "type=bind,src=$SANDBOX_REPO,target=/workspace" \
--mount "type=bind,src=$SANDBOX_REPO/.git,target=/workspace/.git,readonly"
```

This fragment is not a complete container command. Keep the mandatory runtime controls. It does not automatically protect nested repositories, worktree gitdirs, or another mount exposing the same files.

- Resolve worktree/submodule metadata paths only when relevant. Protect them explicitly or omit Git metadata and provide needed version data.
- Read-only protects metadata from modification, not from disclosure.
- Use an approved trusted Git workflow for authorized metadata changes. Review new or changed repository-controlled hooks, filters, fsmonitor commands, and helpers before their first execution.
- First validate new hook/check code in the approved sandbox. A trusted Git workflow whose existing approval covers those reviewed hooks may execute them during the commit. Otherwise use an existing authorized execution path; pause only the affected commit if none exists.
- Preserve required checks; do not bypass them with blanket `--no-verify` or hook disabling. Reuse unchanged tooling, configuration, and hook review instead of auditing Git before every status, commit, or diff.