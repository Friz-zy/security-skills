# Rust

Use for Cargo dependencies, features, workspace patches, or toolchain changes.

- Use the project's committed `Cargo.lock` for applications and binaries.
  Prefer locked verification, then offline/frozen execution when feasible.
- Treat `build.rs`, procedural macros, generators, and native build dependencies
  as executable dependency code even when invoked by normal compilation.
- Review new crates, feature changes, `[patch]`/replacement sources, Git revisions,
  native libraries, and workspace configuration that changes resolution.
- Pin Git sources to immutable commits. Use native registry checksum evidence;
  do not silently accept new bytes under the same expected version/digest.
- Inspect relevant `.cargo/config*` without exposing registry credentials.
- Keep library compatibility ranges when appropriate; verify the resolved graph
  rather than demanding application-style pinning in every published library.
- Execute required build code in the approved sandbox and reuse unchanged checks.
