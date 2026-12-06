# Firecracker MicroVMs

Reuse only an operator-approved Firecracker + jailer configuration. This is
scoped guidance for selecting and running a Firecracker microVM sandbox; it is
not a recipe to harden an arbitrary Firecracker invocation.

## Security Boundary Checklist

- **Always run Firecracker through the `jailer` binary** from the same release.
  The jailer establishes the defense-in-depth process boundary: chroot, cgroups,
  namespaces, and uid/gid drop.
- Run the jailer as root (required for `mknod` of `/dev/kvm`, `/dev/net/tun`,
  `/dev/urandom`, `/dev/userfaultfd` inside the chroot), but the jailed
  Firecracker process runs as the specified unprivileged `--uid`/`--gid`.
- Use `--new-pid-ns` to isolate the process namespace.
- Use `--netns` to place the microVM in a dedicated network namespace.
- Use `--cgroup`/`--parent-cgroup` to enforce CPU, memory, and I/O limits.
- Use `--chroot-base-dir` to restrict the filesystem view.
- Preserve Firecracker's seccomp filters.
- Do not inject runtime credentials into the microVM image or jailer
  configuration, and do not embed private credentials in any artifact; use
  scoped credential binding outside the VM boundary.
- Use a statically linked Firecracker binary matching the jailer version.

## Jailer Invocation Template

```bash
jailer --id <unique-vm-id> \
       --exec-file /path/to/firecracker \
       --uid <non-root-uid> \
       --gid <non-root-gid> \
       --cgroup-version 2 \
       --cgroup <controller-file=value> \
       --parent-cgroup <parent-cgroup> \
       --netns /var/run/netns/<vm-netns> \
       --chroot-base-dir /path/to/chroot \
       --new-pid-ns \
       --daemonize \
       -- --api-sock /run/firecracker.socket
```

## Network Attachment

For offline workloads, omit virtual NICs and review other guest-to-host
channels separately. If networking is authorized, the Firecracker
`network-interfaces` configuration names the host TAP via `host_dev_name`;
jailer `--netns` joins an existing namespace. Neither option establishes
an egress policy. Verify the approved host-side boundary separately.

## Disk Images

Stage inputs in dedicated virtio-block disk images (`path_on_host`) and
set `is_read_only: true` for input drives. Use separate task-owned images
for writes. Follow [Filesystem mounts](filesystem-git-caches.md#filesystem-mounts),
[Git protection](filesystem-git-caches.md#git-protection), and [credential boundaries](../SKILL.md#mandatory-boundaries).

## Identity and Privilege

- Jailer runs as root (for device mknod/chroot); Firecracker process runs
  as `--uid`/`--gid` (non-root, typically 1000/1000 or dedicated IDs).
- Use non-overlapping UID/GID maps per microVM when running multiple
  (`security.idmap.isolated` equivalent via distinct `--uid`/`--gid`).
- Restrict host access to the API socket. The `--api-sock` path passed to
  Firecracker is interpreted inside the jail.

## Preflight Checks (Host)

- [ ] KVM available (`/dev/kvm` accessible to jailer user)
- [ ] `/dev/net/tun`, `/dev/urandom` present
- [ ] `/dev/userfaultfd` present (for snapshot/lazy-loading support)
- [ ] Statically linked `firecracker` and `jailer` binaries match version
- [ ] Target `--uid`/`--gid` exist and are unprivileged
- [ ] Configured cgroup v2 controllers and parent hierarchy are available
- [ ] Network namespace creatable (`ip netns add` works)
- [ ] Chroot base directory exists and is minimal (only required files)
- [ ] API socket directory permissions 0700, owned by operator

## Preflight Checks (Guest)

- [ ] Kernel: `vmlinux` with `CONFIG_VIRTIO`, `CONFIG_VIRTIO_NET`,
  `CONFIG_VIRTIO_BLK`, `CONFIG_VIRTIO_CONSOLE`, `CONFIG_SERIAL_8250`
- [ ] Boot args: `console=ttyS0 reboot=k panic=1` (+ `keep_bootcon` on aarch64)
- [ ] Rootfs: minimal ext4/squashfs image, read-only where possible
- [ ] Guest runs workload as non-root user

## Container-in-VM

Firecracker microVMs commonly run containerd (via firecracker-containerd)
or Kubernetes (via Kata Containers). The container isolation boundary is
**inside** the microVM. Apply container sandbox rules (linux-containers.md)
inside the guest. Verify guest container networking and the VM's host-side
network boundary separately.

## Cleanup

Use the approved supervisor to stop the microVM before releasing its jail,
API socket, TAP, namespace, or cgroup. Follow [Caches and outputs](filesystem-git-caches.md#caches-outputs).

## Targeted Read-Only Inspection

For the named microVM, review only the relevant jailer launch settings:
chroot, process identity, cgroup, network attachment, and local boot media.
Check ownership and access on its specific control socket without sending
requests. Static review is not a dry run or proof of enforcement.

## Sources

- [Firecracker Jailer Documentation](https://github.com/firecracker-microvm/firecracker/blob/main/docs/jailer.md)
- [Firecracker Getting Started](https://github.com/firecracker-microvm/firecracker/blob/main/docs/getting-started.md)
- [Firecracker block devices](https://github.com/firecracker-microvm/firecracker/blob/main/docs/block.md)
- [Firecracker Design - Sandboxing](https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md)
- [VM guest images](vm-guest-images.md)
