# Go

Use for `go.mod`, `go.sum`, workspaces, tools, proxies, or replacement changes.

- Keep native module integrity and public checksum-database verification enabled.
  Do not replace SumDB with a weaker hand-computed archive fingerprint.
- Treat `go.sum` as checksum evidence, not a complete lockfile or vulnerability
  verdict. Review the resolved graph and actual target platform.
- Review `replace`, workspace/module sources, `GOPROXY`, `GONOSUMDB`, and
  `GOPRIVATE`. Scope private exceptions; do not globally disable verification.
- Avoid disclosing private module names to public proxies, checksum services,
  or advisory APIs. Use scoped runtime credentials for authorized sources.
- Distinguish downloading module data from `go run`, `go install`, build/test,
  generators, cgo, and automatic toolchain acquisition. The latter need their
  applicable dependency and sandbox checks.
- Do not use a pseudo-version's commit timestamp as authoritative registry
  publication time. State unknown age and follow the configured exception path.
- Reuse existing verification/tests/vet/vulnerability tooling. Add race or fuzz
  execution only when relevant to the task, not as a universal installation gate.

Primary reference: [Go module authentication](https://go.dev/ref/mod#authenticating).
