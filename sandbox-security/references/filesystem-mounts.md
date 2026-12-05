# Mount the Minimum

- Prefer required source paths read-only and separate writable cache, temp, build, and output directories. Routine approved work may use a scoped writable workspace when the task needs it.
- Exclude secrets, unrelated configuration, nested mounts, and alternate writable aliases. Never mount host `/` or an entire home, even read-only.
- For hostile code, use a staged workspace with no unnecessary metadata and transfer only reviewed outputs back into the trusted workspace.
- Preserve the host's required access controls. Do not fix permission errors with broad chmod/chown, disabled labeling, or extra privileges.