# Desktop Environments

These examples use Linux containers. Reuse the configured Docker Desktop,
Podman Machine, or WSL2 environment; do not create another VM or reinstall
a runtime solely for the task.

## macOS: Docker Desktop or Podman Machine

- Apply the same Linux capability, privilege, mount, and network controls
  inside the existing VM.
- Scope native host file sharing to the required workspace. A VM does
  not make a mounted home directory or credential socket safe — see
  [Filesystem mounts](filesystem-git-caches.md#filesystem-mounts).
- Use the Linux container user's IDs and the runtime's existing mapping.
  Do not assume macOS UID/GID values behave like native Linux bind mounts.
- Use the inspected local image ID and prevent implicit image pulls.
- Prefer task-owned volumes for writable caches when host permissions
  differ. Do not use privileged mode or broad host permission changes.

Example for a configured Docker Desktop Linux engine:

```sh
docker run --rm \
  --pull=never \
  --user "$SANDBOX_RUN_UID:$SANDBOX_RUN_GID" \
  --cap-drop=ALL \
  --security-opt=no-new-privileges \
  --network=none \
  --read-only \
  --tmpfs /tmp:rw,nosuid,nodev,mode=1777,size=256m \
  --mount "type=bind,src=$SANDBOX_WORKSPACE,target=/workspace,readonly" \
  --workdir=/workspace \
  --env HOME=/tmp \
  --entrypoint /bin/sh \
  "$SANDBOX_IMAGE_ID" -c 'id; pwd'
```

For Podman Machine use the approved machine mapping and the Podman
container controls. Do not assume every native-Linux rootless option is
supported identically by a remote client.

## Windows: Docker Desktop and PowerShell

Use Linux container mode. Set `SandboxWorkspace` to a scoped absolute
directory and `SandboxImageId` to the inspected local image ID. Select
non-root `SandboxRunUid`/`SandboxRunGid` compatible with the image.

```powershell
docker run --rm `
  --pull=never `
  --user "${SandboxRunUid}:${SandboxRunGid}" `
  --cap-drop=ALL `
  --security-opt=no-new-privileges `
  --network=none `
  --read-only `
  --tmpfs /tmp:rw,nosuid,nodev,mode=1777,size=256m `
  --mount "type=bind,src=$SandboxWorkspace,target=/workspace,readonly" `
  --workdir=/workspace `
  --env HOME=/tmp `
  --entrypoint /bin/sh `
  $SandboxImageId -c 'id; pwd'
```

- Apply [Filesystem mounts](filesystem-git-caches.md#filesystem-mounts), [Git protection](filesystem-git-caches.md#git-protection),
  and [credential boundaries](../SKILL.md#mandatory-boundaries) to paths and
  services exposed through the desktop VM as well as container mounts.
- Keep offline execution offline; Desktop networking and host forwarding
  are not equivalent to a destination-restricted fetch profile.

## WSL2 and Native Windows Workloads

- Use the Linux examples from an approved WSL2 environment with Linux
  paths; mount only the required part of `/mnt/c` when it is needed.
- WSL2 itself is not a substitute for the configured workload boundary
  when it exposes host files or integration capabilities to untrusted code.
- Native Windows containers do not use Linux capabilities or seccomp.
  Use an existing operator-approved Windows isolation profile; do not
  claim these Linux templates enforce equivalent controls there.

## Targeted Read-Only Inspection

Check host shares and forwarding for the named desktop VM or WSL2
distribution in the approved settings. Separately compare the named
container's mounts, network mode, and privilege settings with its launch
record. Use the [filtered container checks](linux-containers.md#targeted-read-only-inspection)
in the approved context where applicable. Neither layer establishes the
other's isolation.

## Sources

- [Docker Desktop WSL2 backend](https://docs.docker.com/desktop/features/wsl/)
- [Podman Machine](https://docs.podman.io/en/stable/markdown/podman-machine.1.html)
- [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [Docker container inspect](https://docs.docker.com/reference/cli/docker/container/inspect/)
- [Podman container inspect](https://docs.podman.io/en/stable/markdown/podman-container-inspect.1.html)
- [Podman machine inspect](https://docs.podman.io/en/stable/markdown/podman-machine-inspect.1.html)
