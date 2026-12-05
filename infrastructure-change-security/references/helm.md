# Helm

Use for chart dependencies, values, rendering, hooks, and release operations.

## Review

- Identify the chart source and version, dependency lock, release name,
  namespace, values, and intended install, upgrade, rollback, or removal.
- Check new chart dependencies through `supply-chain-security-check`.
  Verify configured provenance when available or required by project policy.
- Inspect rendered permissions, workloads, host mounts, network exposure,
  CRDs, hooks, and persistence changes relevant to the task.
- Treat plugins and post-renderers as executable components. Review their
  permissions and data access; rendered input may contain secret values.
- Check the installed Helm major version before selecting plugin or
  post-renderer commands. Do not copy version-specific flags blindly.

## Render Before Applying

- Render locally with reviewed dependencies and sanitized values where possible.
- Keep rendered secrets out of chat, logs, and public artifacts. Use the Core
  credential-handling reference for required sensitive values.
- Review whether the selected rendering mode or extensions contact the cluster
  or execute external code. Do not assume every template/dry-run mode is offline.
- Use available chart validation and relevant project checks. Syntax success
  does not establish that hooks or permissions are appropriate.

## Release Effects

- Keep the reviewed chart, values, and rendered behavior consistent with the
  actual release operation; re-evaluate materially changed inputs.
- Include hook jobs and their side effects in the authorized scope. Plan
  cleanup for hook resources that the release lifecycle does not remove.
- Inspect ownership adoption, force replacement, CRD changes, and removal
  before using options that could affect existing resources or data.
- Do not treat rollback options as database recovery. A hook or application
  migration may require a separate forward fix or backup restoration.
- Confirm release state and relevant workload behavior after execution.

## Official References

- [Chart hooks](https://docs.helm.sh/docs/topics/charts_hooks/)
- [Plugins](https://helm.sh/docs/plugins/overview/)
- [Post-rendering](https://helm.sh/docs/topics/advanced/) — check version caveats.
