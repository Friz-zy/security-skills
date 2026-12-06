# Stage 2: Fetch Approved Artifacts

- Fetch the selected immutable artifacts with native transport and integrity checks enabled. Keep downloads in task-scoped staging.
- Disable dependency/project lifecycle hooks, plugins, and build backends for a fetch advertised as data-only. Review effective options once.
- A standard public fetch may use normal outbound internet with no destination-level containment claim. Do not require firewall inspection, a custom proxy, or user approval merely because egress is not allowlisted.
- Give that client only required public coordinates/metadata and staging paths; omit secrets and unrelated confidential workspace content.
- Use a contained-fetch or artifact-broker profile only when it already exists or the task explicitly requires it. Rely on its trusted enforcement evidence; a proxy variable or a successful probe is not proof of containment.
- Unexpected artifact identities, source changes, or integrity mismatches require review of that delta; never silently replace the expected digest.
- **Client-configuration constraints** — see Stage 1 [Resolve metadata](resolve-metadata.md)
  ("Constrain untrusted client configuration"): untrusted input validation, HTTPS redirects and
  network restrictions, host-change and digest rules, no credential forwarding, and no scope or
  integrity expansion. The fetch-specific rules below apply to artifacts accepted into staging.
- Validate that the fetched artifact matches the authorized selection (name, version, digest, source)
  before accepting it into staging.
- Preserve TLS and the task-scoped staging boundary: confine downloads to the staging directory with
  no symlinks or path traversal outside the approved boundary, and fail closed on any actual
  restriction or integrity mismatch.