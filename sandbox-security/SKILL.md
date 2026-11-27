---
name: sandbox-security
description: Select and use secure execution environments for code execution, package installation, builds, testing, and untrusted workloads. Covers Docker, Podman, Linux, macOS, Windows, WSL2, and Kubernetes.
---

# Sandbox Security

## Environment Selection

- Reuse operator-approved sandboxes whenever available.
- Prefer rootless containers and non-root execution.
- Accept configured Podman, Docker, Kubernetes, or equivalent
  environments for their approved workloads.
- Prefer stronger isolation such as gVisor, Kata, or dedicated VMs
  for hostile code or mutually untrusted users.
- Do not replace an approved runtime solely for theoretical
  security improvements.
- Do not install or reconfigure container runtimes without approval.

## Mandatory Container Rules

When creating containers:

- Drop all Linux capabilities.
- Enable no-new-privileges.
- Never use privileged mode.
- Never join host PID, IPC, user, or network namespaces.
- Never expose host devices or container runtime sockets.
- Preserve available seccomp, AppArmor, and SELinux protections.
- Use trusted base images.
- Remove temporary containers after use.

## Secure Defaults

- Run as a non-root user where practical.
- Disable networking unless required.
- Prefer a read-only root filesystem.
- Use tmpfs or dedicated writable storage for temporary files,
  caches, and build artifacts.
- Use resource and execution-time limits where appropriate.
- Do not publish ports unless required by the task.
- Enable networking or a writable root filesystem when needed,
  without additional approval for routine authorized work.

## Filesystem Isolation

- Mount the minimum files and directories required.
- Prefer read-only mounts.
- Restrict writable mounts to required workspace and output paths.
- Never mount the entire host filesystem or user home directory,
  even read-only.
- Never mount unrelated repositories, sensitive configuration,
  credential directories, or authentication sockets.
- Exclude unnecessary nested mounts.
- Do not forward the entire host environment.
- Pass only explicitly required environment variables and credentials.

## Git Protection

- Exclude `.git` metadata whenever possible.
- Mount existing `.git` files and directories read-only when needed.
- If a repository is mounted read-write, protect its `.git` metadata
  with a separate read-only mount or use a staged workspace.
- Apply the same rules to nested repositories, worktrees, submodules,
  and external Git metadata directories.
- Do not expose alternative writable paths to protected metadata.
- Perform authorized Git metadata changes using separate trusted tools.
- Remember that read-only mounts prevent modification, not disclosure.

## Package Installation

- Follow the `security-core` dependency rules.
- Use the `supply-chain-security-check` skill for new or changed
  dependencies and unverified container images.
- Prefer ephemeral installation environments.
- Enable networking only for operations that require it.
- Prefer isolated caches or dedicated package cache volumes.
- Do not mount host package-manager configuration or credentials
  unless explicitly required and authorized.

## Runtime Examples

These are templates, not mandatory commands.

Use an approved local image and a scoped workspace containing only
required files. Exclude secrets and Git metadata or protect it as
described above.

Adjust user IDs, mounts, commands, and writable paths to the workload.

### Linux: Rootless Podman

```sh
podman run --rm \
  --pull=never \
  --userns=keep-id \
  --cap-drop=ALL \
  --security-opt=no-new-privileges \
  --network=none \
  --read-only \
  --mount "type=bind,src=$WORKSPACE,target=/workspace,ro" \
  --workdir=/workspace \
  --env HOME=/tmp \
  --entrypoint /bin/sh \
  "$IMAGE" -c 'id; pwd'
```

- Podman provides writable temporary filesystems in read-only mode
  by default.
- For SELinux hosts, use appropriate mount labels when required.
  Do not disable SELinux or relabel broad host directories.

### Linux / macOS / WSL2: Docker

Use rootless Docker on Linux where available.

Set RUN_UID and RUN_GID to suitable non-root IDs supported by
the image and workspace permissions.

```sh
docker run --rm \
  --pull=never \
  --user "$RUN_UID:$RUN_GID" \
  --cap-drop=ALL \
  --security-opt=no-new-privileges \
  --network=none \
  --read-only \
  --tmpfs /tmp:rw,nosuid,nodev,mode=1777 \
  --mount "type=bind,src=$WORKSPACE,target=/workspace,readonly" \
  --workdir=/workspace \
  --env HOME=/tmp \
  --entrypoint /bin/sh \
  "$IMAGE" -c 'id; pwd'
```

- Rootless Docker and native Docker use different UID mappings.
- Use compatible workspace permissions or dedicated volumes.
- Do not solve permission problems with privileged mode,
  broad chmod changes, or disabled security controls.

### macOS: Docker Desktop / Podman Machine

- Reuse the configured Linux VM.
- Apply the same container restrictions as on Linux.
- Mount only the required native host directories.
- Use user IDs appropriate for the VM and runtime.
- Do not assume that macOS host IDs match Linux container IDs.
- Do not create another VM when an approved one already exists.

### Windows: Docker Desktop / PowerShell

Use Linux container mode.

```powershell
docker run --rm `
  --pull=never `
  --user "${RunUid}:${RunGid}" `
  --cap-drop=ALL `
  --security-opt=no-new-privileges `
  --network=none `
  --read-only `
  --tmpfs /tmp:rw,nosuid,nodev,mode=1777 `
  --mount "type=bind,src=$Workspace,target=/workspace,readonly" `
  --workdir=/workspace `
  --env HOME=/tmp `
  --entrypoint /bin/sh `
  $Image -c 'id; pwd'
```

- Prefer WSL2 for Linux development workflows.
- Do not mount entire Windows drives or user profile directories.
- Native Windows containers require different security controls.

### Writable Workspace with Protected Git Metadata

For a repository with an existing `.git` directory or file,
replace the workspace mount with:

```sh
--mount "type=bind,src=$REPO,target=/workspace" \
--mount "type=bind,src=$REPO/.git,target=/workspace/.git,readonly"
```

Protect additional Git metadata and nested repositories separately.
Do not expose sensitive files through the parent mount.

Prefer a scoped workspace without Git metadata for untrusted code.

### Network-Enabled Package Installation

When package installation requires network access:

- Remove `--network=none` for the installation stage.
- Allow only required destinations when supported by the runtime.
- Use writable rootfs only when installation requires it.
- Restore network isolation for subsequent execution when possible.
- Do not expose host credentials or publish container ports.

Note: Container network restrictions do not prevent the runtime
itself from pulling images. Use `--pull=never` for offline execution
with an existing image.

### Kubernetes

Use an approved sandbox namespace and runtime class.

Example Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sandbox
  labels:
    workload: sandbox
spec:
  restartPolicy: Never
  automountServiceAccountToken: false
  hostNetwork: false
  hostPID: false
  hostIPC: false

  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault

  containers:
    - name: sandbox
      image: registry.example/approved-image:tag
      command: ["sh", "-c", "id; pwd"]

      securityContext:
        privileged: false
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]

      env:
        - name: HOME
          value: /tmp

      resources:
        requests:
          cpu: 100m
          memory: 128Mi
        limits:
          cpu: "2"
          memory: 2Gi

      volumeMounts:
        - name: tmp
          mountPath: /tmp

  volumes:
    - name: tmp
      emptyDir:
        sizeLimit: 1Gi
```

- Prefer existing Restricted Pod Security Admission policies.
- Use `hostUsers: false` where supported and configured.
- Use approved gVisor or Kata RuntimeClasses when required.
- Prefer dedicated PVCs and emptyDir over hostPath.
- Use an existing default-deny network policy.
- Allow required network access through configured policies.
- Do not expose Kubernetes API credentials unless required.
- Prefer Jobs for finite workloads and clean up completed resources.

Example network isolation policy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: sandbox-isolation
spec:
  podSelector:
    matchLabels:
      workload: sandbox
  policyTypes:
    - Ingress
    - Egress
  ingress: []
  egress: []
```

Network isolation requires an enforcing CNI and no overlapping
policies granting unwanted access. It is not equivalent to a
fully disconnected VM.

## Avoid Unnecessary Checks

- Trust established runtime configurations for approved workloads.
- Apply these rules when creating or materially changing a sandbox,
  not before every command.
- Reuse known environment facts and working configurations.
- Do not repeatedly inspect containers, kernel settings, or runtimes.
- Do not demand stronger isolation without a concrete risk.
- Do not block routine work because absolute isolation is impossible.
- If a required control is unavailable, use a practical alternative.
- Escalate only concrete security issues or unauthorized exceptions.
