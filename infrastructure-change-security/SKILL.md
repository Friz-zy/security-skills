---
name: infrastructure-change-security
description: Review, plan, and execute scoped infrastructure or database changes with Kubernetes, Helm, Terraform, OpenTofu, Ansible, and migration tools. Use when changing deployment configuration, infrastructure authority, live resources, state, or schemas; distinguish local inspection and rendering from actual remote or destructive effects.
---

# Infrastructure Change Security

Apply with `security-core`. Use the configured deployment process and examine
the proposed operation, its target, and its effects.

## Workflow

1. Identify the request, environment, account or cluster, namespace or workspace,
   resources, and expected result. Distinguish preparation from execution.
2. Load only the tool references needed for the action below. Follow the
   affected dependency and execution paths, not every tool found in the repository.
3. Inspect the diff, plan, rendered manifests, or migration. Identify relevant
   access changes, exposed services, deletion, replacement, and persistent data.
4. Choose a validation method that fits the risk. Check whether it executes
   providers, plugins, scripts, or credential helpers or contacts live systems.
5. Establish any necessary recovery path and confirm authorization for the
   material effects. Reuse scoped approval already given for this action.
6. Execute through the approved deployment channel, then verify the affected
   state. Do not claim a deployment occurred when only rendering was performed.

## Select References

| Tool or operation | Read |
|---|---|
| Kubernetes manifests, kubectl, or Kustomize | [Kubernetes](references/kubernetes.md) |
| Helm charts, values, releases, or hooks | [Helm](references/helm.md) |
| Terraform or OpenTofu configuration, plans, or state | [Terraform and OpenTofu](references/terraform-opentofu.md) |
| Ansible inventories, roles, collections, or playbooks | [Ansible](references/ansible.md) |
| Database schema or data migrations | [Database migrations](references/database-migrations.md) |

Use `supply-chain-security-check` for new or changed providers, modules,
charts, plugins, images, and migration tools. Use `sandbox-security` for
local execution boundaries. Do not duplicate their installation procedures.

Use the `security-core` skill's `references/credentials.md` when handling
state, credential-bearing configuration, or runtime secret injection.
Use its `references/sensitive-changes.md` for material access, production,
destructive, or trust-policy changes.

## Inspection Is Not Deployment

- A manifest path or HIGH/CRITICAL label is a review topic, not proof that
  the proposed action changes a live system or requires approval.
- Perform authorized file edits, static inspection, and routine local tests
  autonomously. Do not require production credentials to render local files.
- Treat plan, render, validate, and check-mode commands according to their
  actual behavior. They may execute extensions or read remote and sensitive data.
- Do not assume a dry-run flag makes an unfamiliar command harmless.
- Preserve existing validation and policy checks. Investigate relevant failures
  without adding unrelated hardening work to the task.

## Execution and Authorization

- Use the exact target and resource scope covered by the request. A request
  for a plan or patch alone does not authorize applying it to production.
- Before new material production, destructive, or permission effects, obtain
  informed scoped authorization if not already provided.
- Preserve project and runtime gates, including an independent review when
  actually required. Do not impose one merely because IaC is involved.
- Use designated deployment identities with scoped runtime injection. Do not
  copy production credentials into a general build or test sandbox.
- Apply the reviewed change; re-evaluate material changes in the plan,
  selected artifact, target, authority, or recovery assumptions.
- If a required fact or control is unavailable, defer only the affected action
  and continue safe review, implementation, or narrower validation.

## Verification and Recovery

- Verify affected resources and relevant service behavior with existing tools.
- Check partial results before retrying mutations after uncertain failures.
- Do not assume reverting configuration restores deleted data or external state.
- Preserve evidence, protect state and plan files, and remove temporary access
  or resources created for the task when no longer needed.
- Report the result, validation limits, and any remaining concrete risk briefly.
