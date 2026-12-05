# Kubernetes

Use for manifests, kubectl operations, Kustomize, and workload deployment.

## Review the Affected Resources

- Confirm cluster context, namespace, resource names, and whether the operation
  is local rendering, an API read, server validation, or a mutation.
- Inspect changed RBAC, service accounts, token mounts, admission controls,
  host namespaces, hostPath volumes, capabilities, privileged mode, and sysctls.
- Review service exposure, ingress and egress, storage deletion or replacement,
  and cross-namespace effects relevant to the change.
- Prefer namespaced permissions and dedicated workload identities. Preserve
  established runtime restrictions; assess necessary system-component privileges
  explicitly rather than weakening a cluster-wide policy to deploy one workload.
- Identify CRDs, webhooks, and controllers whose installation affects other
  namespaces. Include their actual scope in the deployment review.

## Local and Remote Execution

- Render without live credentials when possible. Treat new remote Kustomize
  sources and executable plugins as dependencies, not passive configuration.
- Review kubeconfig origin and any executable credential helper before using
  unfamiliar configuration. Do not print embedded tokens or certificates.
- Distinguish local checks from server-side validation, which contacts the
  cluster and uses its admission path. Use the authorized context for each.
- Apply through the configured deployment channel. Do not bypass GitOps or
  policy enforcement because direct kubectl access happens to be available.
- Keep namespace selectors and deletion scope explicit. Review prune, force,
  ownership-transfer, and replacement effects before using them.

## Verification

- Check the changed resources and their relevant rollout, readiness, or access
  behavior. Use existing checks rather than inventing a cluster-wide audit.
- For stateful changes, distinguish application rollback from volume or data
  recovery. Confirm the recovery path before destructive execution.
- A successful API response is not proof of a healthy rollout; report partial
  state and investigate before retrying or expanding the change.

## Official References

- [Kubernetes security checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)
