# Lua

Use for LuaRocks, rockspecs, native modules, and package source changes.

- Review rockspec source URLs, selected revisions, build/install commands,
  native libraries, and secondary downloads.
- Use supported pinned/locked resolution and native integrity checks; do not
  invent a lock mechanism unsupported by the installed LuaRocks version.
- Treat rock build/install instructions and evaluated package configuration
  as executable code; run required reviewed execution in the sandbox.
- Prefer an isolated project tree. Host/global installation needs approval.
- Keep registry credentials out of configuration dumps and public queries.
- Reuse unchanged findings and report missing advisory coverage explicitly.
