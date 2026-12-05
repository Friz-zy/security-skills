# Linux Containers

Use the existing approved runtime as the normal host user. These templates
assume an approved local image with `/bin/sh`, a scoped workspace, and
permissions compatible with the selected container user. Set all variables
to task-specific values; do not mount a home directory as the workspace.

## Rootless Podman

Set `SANDBOX_IMAGE_ID` to the inspected immutable local image ID and
`SANDBOX_WORKSPACE` to the absolute scoped input path.

```sh
podman run --rm \
  --pull=never \
  --userns=keep-id \
  --cap-drop=ALL \
  --security-opt=no-new-privileges \
  --network=none \
  --read-only \
  --tmpfs /tmp:rw,nosuid,nodev,mode=1777,size=256m \
  --mount "type=bind,src=$SANDBOX_WORKSPACE,target=/workspace,ro" \
  --workdir=/workspace \
  --env HOME=/tmp \
  --entrypoint /bin/sh \
  "$SANDBOX_IMAGE_ID" -c 'id; pwd'
```

`keep-id` creates a user namespace; equal numeric UID values do not mean
that the host user namespace is shared. Do not run this rootless example
through `sudo` or override an established mapping to obtain more access.

## Docker

Use rootless Docker if already configured. Otherwise retain the approved
daemon configuration. `--user` selects the workload UID; it does not by
itself enable user-namespace remapping.

Set `SANDBOX_RUN_UID` and `SANDBOX_RUN_GID` to suitable non-root IDs for
the image and runtime, rather than assuming host IDs map identically.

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

## Adapt Only the Required Boundary

- Replace the smoke command with the reviewed task command. Preserve
  capability dropping, no-new-privileges, and the scoped mount set.
- Prefer a separate writable output directory or task-owned volume over
  making all inputs writable. Protect `.git` separately if the source
  workspace needs write access.
- Omit `--network=none` only for an authorized network operation. Do not
  use host networking. A normal outbound network is not an egress allowlist.
- Omit `--read-only` only when dedicated writable paths are insufficient.
- Preserve SELinux labels. On SELinux hosts use a narrowly scoped mount
  label supported by the runtime, such as a private `:Z` bind mount when
  appropriate; do not disable labeling or relabel broad/shared host paths.
- Apply PID, memory, CPU, and timeout settings already supported by the
  environment. Do not rebuild cgroup or firewall configuration for a test.
- Retain `--pull=never` for offline local-image execution. Container
  network settings do not prevent the daemon from fetching an image.
- Remove only task-created containers and volumes after their last use;
  do not run broad prune/cleanup against shared runtime state.

## Sources

- [Podman run](https://docs.podman.io/en/stable/markdown/podman-run.1.html)
- [Docker run](https://docs.docker.com/engine/containers/run/)
- [Docker user namespaces](https://docs.docker.com/engine/security/userns-remap/)
