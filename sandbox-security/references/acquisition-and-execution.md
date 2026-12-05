# Acquisition and Execution Stages

Keep the boundary appropriate to what actually runs. Do not build a
multi-service acquisition system when ordinary reviewed tooling suffices.

## 1. Resolve Metadata

- Use maintained, approved clients to identify exact package versions,
  artifacts, sources, and the necessary dependency graph.
- Resolve new graph entries before treating them as approved artifacts.
  Discovery of transitive packages is expected; review the resulting delta
  through `supply-chain-security-check` before installation/execution.
- Do not silently rewrite an existing lockfile during verification.
- Use data-only metadata operations where supported. Some backends,
  plugins, scripts, or source packages execute code even during resolution.
  If required, move that step into the execution boundary rather than
  calling it a data-only fetch or abandoning the whole task.

## 2. Fetch Approved Artifacts

- Fetch the selected immutable artifacts with native transport and
  integrity checks enabled. Keep downloads in task-scoped staging.
- Disable dependency/project lifecycle hooks, plugins, and build backends
  for a fetch advertised as data-only. Review effective options once.
- A standard public fetch may use normal outbound internet with no
  destination-level containment claim. Do not require firewall inspection,
  a custom proxy, or user approval merely because egress is not allowlisted.
- Give that client only required public coordinates/metadata and staging
  paths; omit secrets and unrelated confidential workspace content.
- Use a contained-fetch or artifact-broker profile only when it already
  exists or the task explicitly requires it. Rely on its trusted enforcement
  evidence; a proxy variable or a successful probe is not proof of containment.
- Unexpected artifact identities, source changes, or integrity mismatches
  require review of that delta; never silently replace the expected digest.

## Private Registries

- Use the approved registry integration or a named, scoped read-only
  credential injected into the designated fetch process.
- Bind it to the authorized registry, package scope, task, and duration.
  Avoid exposing raw values to the model, logs, arguments, or build output.
- Do not mount a complete host credential directory or forward ambient
  cloud, AI, SSH, or production credentials to satisfy registry authentication.
- Use the existing destination restrictions/credential mechanism. Do not
  invent a broker prerequisite or claim normal internet access is contained.
- Keep private package coordinates and repository metadata away from
  public advisory services. Use approved internal/local evidence instead.
- Remove the credential before build/test execution. Reuse an existing
  approved binding; seek approval only for a new scope or required gate.
- Runtime image pulls may use the approved runtime credential provider;
  the workload does not need that credential or the runtime socket.

## 3. Install, Build, Test, or Generate

- Verify acquired artifacts before executing hooks, binaries, build
  backends, plugins, macros, tests, or generators in the sandbox.
- Prefer offline execution after fetch. If the task genuinely requires
  network access, restrict the accessible data and use the approved mode.
- Run only reviewed necessary install hooks. Prior approval of a package
  does not approve an unexpected secondary executable download.
- Use non-root execution, all capabilities dropped, and no-new-privileges.
  Use dedicated cache/temp/output paths; use a writable rootfs only if needed.
- Keep credentials out of project/dependency code unless an explicitly
  authorized integration test needs a narrowly scoped test credential.
- Run `security-core` external-script review before executing downloaded
  scripts; never stream a response directly into an interpreter.

## Official Distribution Image Installation

- Use configured official distribution repositories with native signature
  and package-integrity checks. Apply the current Core/Supply Chain policy
  for version selection rather than inventing a second cooldown here.
- Container-local UID 0 is permitted for a bounded image installation
  when required by the package manager. Retain all capability dropping,
  no-new-privileges, and host-isolation rules; use no writable host roots.
- Maintainer scripts are code execution, including when networking is
  needed. Do not describe that installation as a data-only download.
- If installation cannot work with these controls, prefer a prepared
  approved image or a separately approved image-build workflow that meets
  the required boundary. Do not silently add capabilities or use privileged mode.
- Return to a non-root workload without registry credentials for later tests.
- Host/user-wide package installation still needs explicit user approval;
  a container installation failure does not authorize host installation.

## Evidence to Reuse

Keep a short record of the selected artifacts, immutable image identity,
launch/mount/network mode, credential binding names (not values), and result.
Recheck only changed artifacts, scope, or exposure. Do not demand historical
proof for unrelated unchanged dependencies or repeatedly audit the client.
