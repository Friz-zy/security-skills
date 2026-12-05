# Ansible

Use for inventories, roles, collections, plugins, playbooks, and remote execution.

## Review

- Identify the effective inventory, host limit, connection identity, privilege
  escalation, variables, and requested action before contacting targets.
- Treat roles, collections, modules, lookup/filter plugins, inventory scripts,
  and controller-side callbacks as executable dependencies.
- Review changed sources and versions through `supply-chain-security-check`.
  Do not automatically install a collection merely because a playbook names it.
- Inspect changed shell/command tasks, delegation, local actions, file writes,
  handlers, service changes, and privilege escalation.
- Prefer explicit host scope and the permissions required by the task. Avoid
  broad inventory execution when only a small group was authorized.

## Check Mode and Output

- Use check mode where useful, but inspect support and task overrides. It is
  a simulation, and tasks with `check_mode: false` may still execute normally.
- Do not treat unsupported or skipped tasks as successfully validated.
- Remember that inventory and controller-side plugins can run before a remote
  task. Static inspection may be the appropriate first step for unfamiliar code.
- Restrict diff and debug output around credentials or private content.
  Use the Core credential reference rather than dumping effective variables.
- Prefer disposable targets for testing changed remote behavior. Reuse a
  suitable approved test environment without a new infrastructure audit.

## Execution

- Use the authorized inventory and host subset. Account for batches, handlers,
  and delegated tasks when estimating effects and recovery.
- Follow existing production and access gates; do not create an approval gate
  for editing a playbook or reviewing a local check-mode configuration.
- Execute only after material remote or destructive effects are covered by
  the request or additional scoped authorization.
- Check affected hosts and services after execution. Investigate partial runs
  before retrying tasks with non-idempotent effects.

## Official References

- [Check mode and diff mode](https://docs.ansible.com/projects/ansible/latest/playbooks_checkmode.html)
