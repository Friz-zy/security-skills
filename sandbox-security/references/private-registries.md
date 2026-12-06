# Private Registries

- Use the approved registry integration or a named, scoped read-only credential injected into the designated fetch process.
- Bind it to the authorized registry, package scope, task, and duration. Avoid exposing raw values to the model, logs, arguments, or build output.
- Do not mount a complete host credential directory or forward ambient cloud, AI, SSH, or production credentials to satisfy registry authentication.
- Use the existing destination restrictions/credential mechanism. Do not invent a broker prerequisite or claim normal internet access is contained.
- Keep private package coordinates and repository metadata away from public advisory services. Use approved internal/local evidence instead.
- Remove the credential before build/test execution. Reuse an existing approved binding; seek approval only for a new scope or required gate.
- Runtime image pulls may use the approved runtime credential provider; the workload does not need that credential or the runtime socket.

Use the approved binding record and workload launch settings as evidence. Do not query credential stores, retrieve Secret objects, or pull or launch an image merely to check a binding.
