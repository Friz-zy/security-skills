# Dart and Flutter

Use for pub/Flutter dependencies, overrides, builders, and platform plugins.

- Preserve `pubspec.lock` for applications and use the project's supported
  locked resolution. Do not silently resolve unrelated updates during checks.
- Review Git/path dependencies, dependency overrides, build plugins, and
  platform-specific native packages introduced by the change.
- Treat build tooling, generated-code builders, and native plugin compilation
  as executable dependencies, not merely configuration data.
- Apply the relevant native platform controls only when those components are
  involved; do not load every mobile or desktop ecosystem reference by default.
- Use approved isolated tooling rather than arbitrary global activation.
  Host installations retain Core's explicit approval requirement.
- Check generated output with the project's relevant existing tests and review.
