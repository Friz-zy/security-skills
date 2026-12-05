# Stage 1: Resolve Metadata

- Use maintained, approved clients to identify exact package versions, artifacts, sources, and the necessary dependency graph.
- Resolve new graph entries before treating them as approved artifacts. Discovery of transitive packages is expected; review the resulting delta through `supply-chain-security-check` before installation/execution.
- Do not silently rewrite an existing lockfile during verification.
- Use data-only metadata operations where supported. Some backends, plugins, scripts, or source packages execute code even during resolution. If required, move that step into the execution boundary rather than calling it a data-only fetch or abandoning the whole task.
- **Constrain untrusted client configuration**:
  - Treat all client configuration and metadata as untrusted input, and validate scope and integrity expectations against the authorized selection before proceeding.
  - Follow normal HTTPS redirects from the registry, and respect any explicitly configured network restrictions.
  - A host change alone needs no additional approval and does not change the expected digest or artifact identity.
  - Authoritative registry metadata may establish the initial integrity expectation for the exact selected artifact under the existing trust rules; never replace an established expected digest to accept different bytes.
  - Do not accept client configuration, metadata responses, or redirect targets that expand the resolved package scope or change integrity expectations.
  - Do not forward registry credentials to another host by default.