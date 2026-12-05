# Install, Build, Test, or Generate

- Verify acquired artifacts before executing hooks, binaries, build backends, plugins, macros, tests, or generators in the sandbox.
- Prefer offline execution after fetch. If the task genuinely requires network access, restrict the accessible data and use the approved mode.
- Run only reviewed necessary install hooks. Prior approval of a package does not approve an unexpected secondary executable download.
- Use non-root execution, all capabilities dropped, and no-new-privileges. Use dedicated cache/temp/output paths; use a writable rootfs only if needed.
- Keep credentials out of project/dependency code unless an explicitly authorized integration test needs a narrowly scoped test credential.
- Run `security-core` external-script review before executing downloaded scripts; never stream a response directly into an interpreter.