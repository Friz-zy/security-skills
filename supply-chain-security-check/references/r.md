# R

Use for R packages, renv, startup files, repositories, and native dependencies.

- Prefer the project's isolated library and committed `renv.lock`; review the
  actual resolved package/source changes rather than rebuilding the whole graph.
- Treat source-package compilation, configure scripts, native libraries,
  `.Rprofile`, and activation/build code as execution.
- Use the approved sandbox for required unreviewed execution. A private R
  library alone does not isolate a process from the host.
- Check package repositories and sources, including Git-hosted dependencies,
  with the applicable exact-artifact checks.
- Do not install into the user's global library without explicit approval.
- Preserve native integrity/lock evidence and report limitations of available
  vulnerability sources rather than claiming unsupported packages are safe.
