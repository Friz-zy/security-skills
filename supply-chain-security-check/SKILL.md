---
name: supply-chain-security-check
description: Check dependencies before adding, upgrading, newly resolving, or changing their source, artifact, integrity expectation, or executable hooks. Covers application and OS packages, images, Git sources, build tools, plugins, generators, and dependency audits. Use selective ecosystem references and public read-only APIs; reuse unchanged findings.
---

# Supply Chain Security Check

Apply `security-core`. Check what will actually be installed or executed.
Use available HTTP clients and package-manager features; no scanner, MCP,
curl, or jq installation is required just to use this skill.

## Workflow

1. **Define the change.** Prefer platform features or an existing dependency.
   Identify the intended package, source, version, target platform, and use.
   A requested dependency update already authorizes its scoped changes.
2. **Resolve the selection.** Use existing manifests and lock/checksum state.
   For a new graph, fetch metadata from approved sources, then review the
   resolved direct and transitive changes. Do not require unknown transitives
   to be listed before metadata resolution or silently update unrelated locks.
3. **Choose references.** Read only the matching ecosystem and action files
   below. A manifest's presence alone does not require an audit or approval.
4. **Review the delta.** Check new or changed package identities, origins,
   selected artifacts, hooks, and applicable license requirements. Reuse
   unchanged findings. A changed source, digest, or hook is a new decision
   even when the version string is unchanged.
5. **Check evidence.** Verify native integrity and query relevant advisories
   for exact versions. Check malware records for supported ecosystems.
   Previously unchecked dependencies about to execute need current checks,
   not reconstructed historical reviews. Use batch queries where available.
6. **Control execution.** Prefer metadata/download modes without hooks.
   If metadata preparation runs a backend, review that execution and use
   `sandbox-security`; do not call it data-only fetching. Install and execute
   reviewed code in the approved sandbox with only the required network/data.
7. **Verify the result.** Confirm the resulting lock/artifact selection and
   run relevant existing tests. Check any newly resolved entries, reusing
   results for entries already checked. Report findings and coverage briefly.

## Release Age

- For new or changed public application-registry versions, require at least
  **24 hours** since first publication unless an exemption below applies.
  Use authoritative UTC timestamps.
- If age cannot be verified, report that gap; do not invent a date or
  silently waive the rule.
- Verified critical security fixes from the expected upstream maintainer
  may bypass this delay; identity, integrity, and other checks still apply.
- Authenticated official Linux distribution packages use native repository
  integrity and distro advisories instead of the application release delay.
- Do not retroactively quarantine unchanged, integrity-verified lock entries.

## Boundaries and Decisions

- Use scoped runtime-provided credentials for authorized private registries;
  do not copy the host credential set into a sandbox or expose secret values.
- Send public services only necessary public package coordinates. Keep private
  names, manifests, graphs, internal URLs, and credentials out of these requests.
- A registry's reputation does not establish a package publisher's identity.
  Investigate concrete identity mismatches, typos, and unexpected source changes.
- Use native hashes/signatures/checksums. Never replace a mismatched expected
  digest with the received digest to make verification pass.
- Review needed hooks and downloaded scripts before execution. Apply Core's
  external-script rules; do not recursively audit every dependency's source.
- Follow Core's explicit target-specific authorization for host installations
  and upgrades, including user-wide and host-local virtual environments.
  Preserve configured trust-root gates.
  Do not add a new approval gate for routine checked sandbox installations.
- Stop the affected use for a verified malicious artifact, integrity mismatch,
  unresolved applicable serious vulnerability, or unauthorized execution/data
  exposure. Offer a fixed version or narrower path; continue unrelated work.
- Try a bounded retry and a relevant fallback or suitable cached result when
  an advisory source fails. State incomplete coverage; an unavailable optional
  source alone does not block work when other required checks pass.
- Finish once applicable identity, integrity, age, advisory, and execution
  checks are sufficient. Missing optional provenance is not proof of compromise.
- Run a full-graph audit for an initial execution baseline, an explicit audit,
  a relevant new compromise signal, or a required release gate. Do not repeat
  it for every bump, build, or unchanged install.

## Selective References

Read these only when the corresponding operation needs their details:

| Situation | What to check | Reference |
| --- | --- | --- |
| Adding, upgrading, newly resolving, or changing a source, artifact, integrity expectation, or hook | Review the actual lockfile delta, including changed transitives, not the whole graph. Check exact version, origin, selected artifact, hooks, and license; reuse unchanged findings. | [Package Identity](references/package-identity.md), [Evidence Reuse](references/evidence-reuse.md) |
| Exact public version, before installation and after resolution | OSV by exact version as the default; recheck newly resolved entries after resolution and reuse prior evidence; do not duplicate GHSA, RustSec, Go, PyPA, or OpenSSF searches | [OSV API](references/osv-api.md) |
| npm or PyPI malware | Datadog manifest only, never samples; a missing key is unknown, not clean | [Datadog Malware](references/datadog-malware.md) |
| Applicable CVE prioritization | KEV and EPSS only when they change prioritization; neither proves exposure | [CVE Prioritization](references/cve-prioritization.md) |
| Suspected compromise | Prioritize exact artifact hashes and malware indicators over CVEs | [Package Identity](references/package-identity.md), [Evidence Reuse](references/evidence-reuse.md) |
| Advisory source fails | Bounded retry, fallback, or suitable cache; mark incomplete; an unavailable optional source alone does not block | [Advisory Fallback](references/advisory-fallback.md) |
| Release age | At least 24 hours since first publication; native repository integrity for official Linux packages | [Release Age](references/release-age.md) |
| Optional metadata, only as useful | deps.dev, Scorecard, or CIRCL; not a second OSV scan | [deps.dev API](references/deps-dev-api.md) |
| OS packages or container base images | Native distro advisories; match the specific release, package build, and architecture | [OS packages and images](references/os-packages-and-images.md) |
| Deduplicating findings | Merge aliases (CVE/GHSA/OSV/MAL), keep all evidence URLs, respect withdrawn, fixed-version, and platform applicability; never call a package safe from no matches | [Evidence Reuse](references/evidence-reuse.md) |
| Git dependencies and submodules | Expected repository and full immutable commit; moving tags do not pin contents | [Git dependencies](references/git-dependencies.md) |
| Git commit hooks | Review hook scripts before execution | [Git hooks](references/git-hooks.md) |
| IDE/infrastructure plugins, compiler extensions | Treat as executable code; review before enabling | [Plugins and extensions](references/plugins-extensions.md) |
| Code generators and generator plugins | Treat generator plugins as executable; review before running | [Generators](references/generators.md) |
| An unfamiliar package or build tool | Identify the ecosystem, source, and artifact before checks | [Unknown toolchains](references/unknown-toolchains.md) |

Select ecosystem details without loading unrelated languages:

| Ecosystem | Reference | Ecosystem | Reference |
| --- | --- | --- | --- |
| Python | [Python](references/python.md) | JavaScript/TypeScript | [JS/TS](references/javascript-typescript.md) |
| Go | [Go](references/go.md) | Rust | [Rust](references/rust.md) |
| Java/Kotlin/Scala | [JVM](references/jvm.md) | C#/F#/VB | [.NET](references/dotnet.md) |
| PHP | [Composer](references/php.md) | Ruby | [Ruby](references/ruby.md) |
| C/C++ | [Native builds](references/c-cpp.md) | Swift/Objective-C | [Swift](references/swift-objective-c.md) |
| Dart/Flutter | [Dart/Flutter](references/dart-flutter.md) | Elixir/Erlang | [BEAM](references/elixir-erlang.md) |
| Haskell | [Haskell](references/haskell.md) | Clojure | [Clojure](references/clojure.md) |
| Lua | [Lua](references/lua.md) | R | [R](references/r.md) |
| Shell/Make | [Shell](references/shell.md) | PowerShell | [PowerShell](references/powershell.md) |

## Result

Report the checked change, exact affected versions/artifacts, actionable
findings and evidence links, decision, and any material coverage gap.
Use `malicious`, `vulnerable`, `no known match`, or `incomplete`; never `safe`.
Keep machine details in existing lockfiles/check outputs, not a prose dossier
for every transitive package. Do not claim compromise from an advisory alone.
Do not make unsolicited upgrades or suppress findings; complete already
authorized dependency changes without requesting the same permission again.
