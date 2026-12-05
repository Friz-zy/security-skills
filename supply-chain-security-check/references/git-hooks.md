# Git Hooks

Use for new or changed commit hooks (`.pre-commit-config.yaml`, Lefthook, Husky, Git hooks).

- Review hook configuration before initial execution. Treat hook packages and downloaded runtimes as dependencies.
- Pin third-party hooks to the supported immutable revision. Review changes to their execution commands, stages, environments, and network access.
- Use an approved sandbox for newly introduced hooks. Do not install them into the host control environment merely because a repository recommends them.
- Protect `.git` according to `sandbox-security`; run authorized metadata mutations through the configured trusted tools, not by weakening the sandbox.
- Reuse reviewed unchanged hooks. A routine commit does not require a new supply-chain audit; new hook code or expanded authority does.