# QEMU Virtual Machines

Reuse only an operator-approved QEMU command line or managed profile. This is
scoped guidance for selecting and running a QEMU-based VM sandbox; it is not a
recipe to harden an arbitrary QEMU invocation.

## Security Boundary Checklist

- Run QEMU as an unprivileged user. Never launch QEMU as root to access
  `/dev/kvm`, `/dev/net/tun`, or other devices. Use file-descriptor passing or
  configured UNIX groups for device access.
- Enable KVM (`-enable-kvm`) for hardware virtualization; this is the primary
  isolation layer.
- Apply `--sandbox on` (seccomp) to reduce the host kernel attack surface.
- Use SELinux/AppArmor confinement and cgroup resource limits via the
  management tool (libvirt, systemd, or a custom launcher).
- Use Linux namespaces (user, pid, net, mnt) to restrict QEMU's view of host
  resources.
- Prefer the `microvm` machine type (`-M microvm,x-option-roms=off,pit=off,pic=off,isa-serial=off,rtc=off`)
  to minimize emulated device attack surface.
- Use virtio devices (virtio-net, virtio-blk, virtio-serial, virtconsole)
  instead of legacy emulated hardware.

## Network Mode Selection

| Mode | Flag | Isolation Property |
|------|------|-------------------|
| User-mode (SLIRP) | `-nic user,restrict=on` | Guest isolated from host and external networks; only explicit `hostfwd` rules apply. No admin privilege required. |
| TAP (bridged) | `-netdev tap,id=n1,script=,downscript=` | Requires host NET_ADMIN; guest appears on host bridge. Use only with operator-approved bridge profile. |
| None | `-nic none` | No network. Use for fully offline workloads. |

**Prefer `restrict=on` user-mode networking** for routine sandbox work. It
requires no elevated privileges and enforces guest isolation at the QEMU
process level. Do not use host networking (`-nic user` without `restrict=on`)
or bridged TAP unless explicitly authorized.

### Socket Forwarding (Host ↔ Guest)

- Unix socket: `-nic user,hostfwd=unix:/host/path-:guest_port`
- TCP: `-nic user,hostfwd=tcp::host_port-:guest_port`

These are explicit, auditable forwarding rules. They do not grant the guest
general network access.

## Mounts and File Sharing

- Use virtio-9p (`-virtfs local,path=/host/path,mount_tag=tag,security_model=mapped-xattr`)
  or virtio-fs for host↔guest file sharing.
- `security_model=mapped-xattr` or `mapped-file` provides UID/GID mapping
  without requiring root. `passthrough` requires root and is not recommended.
- Mount only required paths. Never expose the host root or an entire home
  directory — see [Filesystem mounts](filesystem-git-caches.md#filesystem-mounts).
- Set `readonly` on the virtfs mount when the guest must not write back.

## Identity and Privilege

- Launch QEMU under a dedicated unprivileged user (`qemu` or task-specific).
- Use `--uid`/`--gid` mapping via the management layer; do not rely on host
  UID/GID equality.
- Drop all capabilities in the launcher; QEMU needs only those granted via
  fd-passing or device groups.

## Preflight Checks (Host)

- [ ] `/dev/kvm` accessible by the launch user/group
- [ ] `--sandbox on` supported by the QEMU build
- [ ] SELinux/AppArmor profile permits the command line
- [ ] cgroup v2 hierarchy available for resource limits
- [ ] User namespaces enabled (`/proc/sys/user/max_user_namespaces > 0`)
- [ ] Network mode selected matches authorized profile (restrict=on user-mode,
  approved TAP bridge, or none)

## Preflight Checks (Guest)

- [ ] Kernel command line includes `console=hvc0` (virtconsole) or `console=ttyS0`
- [ ] Guest runs as non-root user for workload
- [ ] Check [Git protection](filesystem-git-caches.md#git-protection) and [credential boundaries](../SKILL.md#mandatory-boundaries).
- [ ] Virtio drivers loaded (virtio_net, virtio_blk, virtio_console)

## Container-in-VM

QEMU VMs can host container runtimes (Docker, Podman, containerd). The
container isolation boundary is **inside** the VM and does not replace the
VM boundary. Apply the container sandbox rules (linux-containers.md) inside
the guest. The VM's `restrict=on` user-mode network does not automatically
restrict container egress; configure container network policy independently.

## Cleanup

Release launcher-owned file descriptors and cgroup assignments on exit.
Apply [Caches and outputs](filesystem-git-caches.md#caches-outputs) to disks, snapshots, and TAP interfaces.

## Targeted Read-Only Inspection

For the named VM, review the relevant launcher or manager settings for
boot media, process isolation, devices, host shares, NICs, and forwarding.
Use only evidence tied to that VM. Configured settings do not establish
guest enforcement or effective egress denial.

## Sources

- [QEMU Security Documentation](https://github.com/qemu/qemu/blob/master/docs/system/security.rst)
- [QEMU User-mode Networking](https://github.com/qemu/qemu/blob/master/qemu-options.hx)
- [QEMU microvm Machine Type](https://github.com/qemu/qemu/blob/master/docs/system/i386/microvm.rst)
- [VM guest images](vm-guest-images.md)
