# JavaScript and TypeScript

Use for npm, pnpm, Yarn, or Bun dependencies, package scripts, and registry changes.

- Use frozen/immutable mode when installing an existing resolved graph.
  For an authorized dependency change, update only the intended lock entries,
  review the resulting delta, then install from that lock. Review selected
  artifact integrity and unexpected registry/lock changes.
- Pin the package-manager version where supported. Verify the installed
  version's effective settings instead of assuming every manager has the
  same lifecycle-script controls.
- Disable unreviewed install hooks. Use a supported per-package script allowlist,
  bound to reviewed versions where possible. Otherwise use a script-disabled
  locked install, such as `npm ci --ignore-scripts`, followed by only the
  required reviewed hooks in the sandbox.
- Treat `preinstall`, `install`, `postinstall`, and `prepare` as executable code.
  Review changes to script approvals and overrides that could bypass them.
- Review exact versions before `npx`, `npm exec`, `pnpm dlx`, `yarn dlx`, or
  `bunx` can acquire and execute new packages. Prefer existing local pinned tools.
- Keep private package names/graphs out of automatic public audit submissions;
  use approved public-coordinate queries or an internal advisory service.
- Handle `.npmrc`, `.yarnrc*`, and `bunfig.toml` as potentially credential-bearing
  configuration. Do not dump their values into model context or logs.
