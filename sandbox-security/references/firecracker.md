# Firecracker MicroVMs

Reuse only an operator-approved Firecracker + jailer configuration. This is
scoped guidance for selecting and running a Firecracker microVM sandbox; it is
not a recipe to harden an arbitrary Firecracker invocation.

## Security Boundary Checklist

- **Always run Firecracker through the `jailer` binary** from the same release.
  The jailer establishes the defense-in-depth process boundary: chroot, cgroups,
  namespaces, seccomp, and uid/gid drop.
- Run the jailer as root (required for `mknod` of `/dev/kvm`, `/dev/net/tun`,
  `/dev/urandom`, `/dev/userfaultfd` inside the chroot), but the jailed
  Firecracker process runs as the specified unprivileged `--uid`/`--gid`.
- Use `--new-pid-ns` to isolate the process namespace.
- Use `--netns` to place the microVM in a dedicated network namespace.
- Use `--cgroup`/`--parent-cgroup` to enforce CPU, memory, and I/O limits.
- Use `--chroot-base-dir` to restrict the filesystem view.
- The jailer installs seccomp filters automatically; do not disable them.
- Use a statically linked Firecracker binary matching the jailer version.

## Jailer Invocation Template

```bash
jailer --id <unique-vm-id> \
       --exec-file /path/to/firecracker \
       --uid <non-root-uid> \
       --gid <non-root-gid> \
       --cgroup <cgroup-path> \
       --parent-cgroup <parent-cgroup> \
       --netns /var/run/netns/<vm-netns> \
       --chroot-base-dir /path/to/chroot \
       --new-pid-ns \
       --daemonize \
       --api-sock /path/to/firecracker.socket
```

## Network Mode Selection

| Mode | Setup | Isolation Property |
|------|-------|-------------------|
| TAP (user-mode via jailer) | Host creates TAP, passes FD to jailer; jailer configures guest MAC/IP | Guest isolated by host netns + iptables. Requires NET_ADMIN on host for TAP creation. |
| No network | Omit network interface config | Fully offline. Use for air-gapped workloads. |

Firecracker does not provide a built-in SLIRP/user-mode stack. Network
isolation is enforced by the host: the TAP device lives in a dedicated
netns, and host iptables/nftables rules control forwarding. The guest
cannot modify these rules.

### Minimal Network Setup (Host Side)

```bash
# Create dedicated netns
ip netns add vm-<id>

# Create TAP in netns
ip -n vm-<id> tuntap add dev tap0 mode tap
ip -n vm-<id> addr add 172.16.0.1/30 dev tap0
ip -n vm-<id> link set dev tap0 up

# Enable forwarding + NAT in netns (if outbound authorized)
ip -n vm-<id> route add default via <host-gateway>
# Host-side iptables in netns controls egress
```

Pass `--netns /var/run/netns/vm-<id>` to jailer. The Firecracker API
`network-interfaces` configuration references the host-side TAP name.

## Mounts and File Sharing

- Root filesystem: virtio-block device (`/dev/vda`) backed by a read-only
  ext4/squashfs image when possible. Set `is_read_only: true` in the
  drives API for immutable roots.
- Additional data: virtio-block or virtio-9p (via virtio-fs daemon on host).
- **Never** share host directories directly. Use a dedicated, scoped disk
  image or a virtio-fs mount with `security_model=mapped-xattr`.
- Mount only required paths. No whole home, no `.git`, no credential sockets.

## Identity and Privilege

- Jailer runs as root (for device mknod/chroot); Firecracker process runs
  as `--uid`/`--gid` (non-root, typically 1000/1000 or dedicated IDs).
- Use non-overlapping UID/GID maps per microVM when running multiple
  (`security.idmap.isolated` equivalent via distinct `--uid`/`--gid`).
- API socket (`--api-sock`) is the only control path; keep it outside the
  chroot and restrict its filesystem permissions (0600, owned by operator).

## Preflight Checks (Host)

- [ ] KVM available (`/dev/kvm` accessible to jailer user)
- [ ] `/dev/net/tun`, `/dev/urandom` present
- [ ] `/dev/userfaultfd` present (for snapshot/lazy-loading support)
- [ ] Statically linked `firecracker` and `jailer` binaries match version
- [ ] Target `--uid`/`--gid` exist and are unprivileged
- [ ] Cgroup v2 hierarchy writable for `--cgroup` path
- [ ] Network namespace creatable (`ip netns add` works)
- [ ] Chroot base directory exists and is minimal (only required files)
- [ ] API socket directory permissions 0700, owned by operator

## Preflight Checks (Guest)

- [ ] Kernel: `vmlinux` with `CONFIG_VIRTIO`, `CONFIG_VIRTIO_NET`,
  `CONFIG_VIRTIO_BLK`, `CONFIG_VIRTIO_CONSOLE`, `CONFIG_SERIAL_8250`
- [ ] Boot args: `console=ttyS0 reboot=k panic=1` (+ `keep_bootcon` on aarch64)
- [ ] Rootfs: minimal ext4/squashfs image, read-only where possible
- [ ] Guest SSH key injected at build time; no runtime credential injection
- [ ] Guest runs workload as non-root user

## Container-in-VM

Firecracker microVMs commonly run containerd (via firecracker-containerd)
or Kubernetes (via Kata Containers). The container isolation boundary is
**inside** the microVM. Apply container sandbox rules (linux-containers.md)
inside the guest. The microVM's host-enforced network namespace and
iptables rules apply to all container traffic; configure container CNI
plugins to respect the host-side policy.

## Cleanup

- `jailer --id <id> --exec-file ...` cleanup: send `InstanceStop` via API,
  then remove the chroot directory, TAP device, netns, and cgroup.
- Remove only task-created resources: API socket, log file, disk images,
  netns, cgroup.
- Do not run broad `firecracker-containerd` or `containerd` prune against
  shared state.

## Sources

- [Firecracker Jailer Documentation](https://github.com/firecracker-microvm/firecracker/blob/main/docs/jailer.md)
- [Firecracker Getting Started](https://github.com/firecracker-microvm/firecracker/blob/main/docs/getting-started.md)
- [Firecracker Design - Sandboxing](https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md)
- [Firecracker Jailer Source - Device Setup](https://github.com/firecracker-microvm/firecracker/blob/main/src/jailer/src/env.rs)