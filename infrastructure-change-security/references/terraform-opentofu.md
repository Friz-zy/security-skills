# Terraform and OpenTofu

Use for configuration, provider or module changes, planning, applying, and state.

## Sources and Execution

- Identify the CLI version, backend, workspace, account, provider aliases,
  variables, and resource scope used by the proposed operation.
- Review provider selections and checksums in `.terraform.lock.hcl`.
  Pin module sources separately; the provider lock does not lock every module.
- Use `supply-chain-security-check` for changed provider or module artifacts.
  Do not silently upgrade dependencies or rewrite lock state during validation.
- Treat providers, external data programs, provisioners, and wrappers as
  executable code. Inspect changed `local-exec`, `remote-exec`, and data sources.
- Initialization can download components or contact a backend; planning and
  validation can load provider code. Choose the sandbox and credential scope
  for the actual command, not its apparently read-only name.

## Plans and State

- Protect state, variable files, plan files, and machine-readable output as
  potentially secret-bearing. Terminal redaction is not file encryption.
- Use scoped backend access and existing state locking. Do not disable locks
  or force-unlock another operation merely to obtain a successful result.
- Inspect resource additions, replacements, deletions, IAM and network changes,
  provider/account selection, and important unknown values in the relevant plan.
- Record the plan's inputs and target sufficiently to associate it with the
  authorized change without copying secret values into reports.
- Treat a saved plan as a sensitive executable change proposal, not a harmless
  report. Use the reviewed plan for apply where supported by the workflow.

## Applying and Recovery

- A requested plan does not authorize apply. Use existing scoped authorization
  when execution was requested; obtain it for newly discovered material effects.
- Re-evaluate the plan if relevant configuration, dependencies, target, or
  approval scope changes. Follow the tool's stale-state checks.
- Review imports, state moves/removals, backend migration, and destructive
  replacement as real operations with their own affected resources.
- Prepare recovery for destructive changes. State backup alone cannot restore
  deleted infrastructure data; a reverse plan is not a guaranteed rollback.
- Check apply results and affected resources before retrying after partial
  failure. Keep sensitive local plan/state artifacts access-limited.

## Official References

- [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Terraform provider execution](https://developer.hashicorp.com/terraform/plugin/framework/providers)
- [OpenTofu plan](https://opentofu.org/docs/cli/commands/plan/)
