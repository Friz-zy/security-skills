# Shell Scripts and Make

Use for external POSIX shell/Bash/Zsh scripts, Make recipes, and installer code.

- Follow Core's download-review-execute procedure; run the exact reviewed copy.
  Do not pipe network responses into interpreters or `source` remote content.
- Review secondary executable downloads as separate scripts/artifacts. Ordinary
  package-manager dependency handling uses this skill's package checks instead
  of a recursive manual audit of every dependency source file.
- Inspect privilege changes, destructive paths, credential access, network
  destinations, persistence, and shell startup/configuration side effects.
- Quote variables; check filename/path handling, command substitution, temporary
  files, and writes to shared or world-writable locations.
- Treat Make recipes and included build fragments as code when executed.
  Review actual targets rather than assuming a target name means read-only.
- Use strict error handling where semantics permit and existing ShellCheck or
  configured equivalents when useful. Neither is an isolation boundary.
- Use the approved sandbox and reuse a prior review for identical script bytes.
