# PHP / Composer

Use for Composer dependencies, plugins, repositories, and script changes.

- Use `composer.lock` and installation from the selected state. Do not turn
  verification into an unrelated dependency update.
- Review repositories, VCS/path sources, installer plugins, scripts, and
  bootstrap/discovery behavior changed by the operation.
- Use an explicit reviewed plugin allowlist. Do not approve every plugin
  globally to get past an installation prompt.
- Treat plugins, scripts, and installers as executable dependencies; run required
  reviewed code in the sandbox with only necessary access.
- Protect `auth.json` values and private package names. Use configured scoped
  credentials rather than mounting the user's full Composer configuration.
- Prefer isolated project installation; global/host installation requires the
  Core's approval. Reuse unchanged dependency and plugin checks.
