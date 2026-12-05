# Ruby

Use for RubyGems/Bundler dependencies, Gemfile/gemspec changes, and build hooks.

- Use `Gemfile.lock` and the project's frozen/deployment-style verification.
  Review source and exact resolved-version changes instead of updating all gems.
- Treat evaluation of Gemfile/gemspec code, native extension builds, installation
  hooks, Rake tasks, and generators as execution requiring appropriate isolation.
- Review Git/path sources, native libraries, and newly introduced tooling.
- Inspect `.bundle/config` without exposing credentials. Do not disclose private
  gem coordinates through public audit endpoints.
- Use isolated project libraries; host/global installs need explicit approval.
- Reuse configured vulnerability checks and native lock/integrity mechanisms.
  No new scanner installation or full source audit is required by default.
