# Haskell

Use for Cabal, Stack, snapshots, compiler plugins, and native libraries.

- Preserve reproducible dependency state through the project's freeze files,
  snapshots, or supported lock metadata. Review intended version/source changes.
- Treat `Setup.hs`, custom hooks, compiler plugins, Template Haskell, and native
  library builds as executable dependency code.
- Review Git sources and downloaded compilers/tools as well as package changes.
  A normal build may execute macros or custom setup logic.
- Use the approved sandbox for that execution, with only required network/data.
- Do not silently regenerate resolution or expand host-installed toolchains to
  make verification pass. Host installs require explicit approval.
- Use native integrity mechanisms and relevant available advisories; report
  ecosystem coverage gaps without requiring an unrelated scanner rollout.
