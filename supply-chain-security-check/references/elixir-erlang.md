# Elixir and Erlang

Use for Hex, Mix, rebar3, archives, tasks, and native dependencies.

- Preserve `mix.lock`/`rebar.lock` and pin Git sources to immutable revisions.
- Review package sources, archives, Mix tasks, rebar plugins, compile hooks,
  and native implemented function (NIF) dependencies introduced or changed.
- Treat dependency compilation and executable build/configuration code as
  execution. Use the approved sandbox rather than calling it data-only resolution.
- Use available retired-package and vulnerability information for exact versions;
  state unsupported coverage without inventing a clean verdict.
- Keep private Hex/repository credentials out of logs, prompts, and public
  advisory queries. Use scoped runtime-provided access when authorized.
- Reuse unchanged package and task checks; do not rescan the entire application
  for each test run or force additional global tool installations.
