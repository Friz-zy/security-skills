# .NET: C#, F#, and VB

Use for NuGet, dotnet tools, SDK versions, and MSBuild configuration changes.

- Prefer the project's PackageReference and locked restore state where supported,
  including `packages.lock.json`; preserve deliberate project conventions.
- Review package sources/mappings, `global.json`, local tool manifests, and
  relevant `Directory.Packages.props` or `Directory.Build.*` changes.
- Treat MSBuild imports/targets, analyzers, source generators, custom tasks, and
  tools as executable code. Use sandbox execution for restore/build operations
  that evaluate such code; do not assume metadata resolution is inert.
- Keep configured package/repository signer checks enabled. Use native integrity
  evidence for selected artifacts and report concrete mismatches.
- Prefer repository-local tools over new global installs. Host installation
  still requires explicit approval.
- Inspect `NuGet.Config` structure without exposing credentials; use scoped
  runtime-provided access for authorized private feeds.
