# Sandbox Platform Comparison (Linux / macOS / Windows)

This is a cohesive quick-reference comparing VM and container sandbox technologies
across host platforms. It complements the per-technology references
(`qemu.md`, `firecracker.md`, `lima.md`, `incus.md`, `colima.md`,
`windows-hyperv-sandbox.md`, `linux-containers.md`, `desktop-environments.md`).
Load only the rows relevant to the selected platform and workload.

## Platform Availability

| Technology | Linux | macOS | Windows | Notes |
|---|---|---|---|---|
| QEMU (KVM/HVF/TCG) | KVM (native) | HVF (Apple Silicon/Intel) | WHPX/TCG | Primary cross-platform VM engine |
| Firecracker | KVM (x86_64/aarch64) | Not supported | Not supported | Linux-only; microVM focus |
| Lima | KVM/QEMU | VZ/Krunkit/QEMU | WSL2 backend only | macOS-first; wraps QEMU/VZ |
| Incus | LXC (containers) + QEMU (VMs) | Not supported | Not supported | Linux-only; unprivileged by default |
| Colima | QEMU/KVM | VZ/Krunkit/QEMU | Not supported | Wraps Lima; Docker/containerd runtime |
| Docker / Podman | native (rootless preferred) | Docker Desktop / Podman Machine (VM) | Docker Desktop / Podman (WSL2) | Container boundary; see linux-containers.md, desktop-environments.md |
| Hyper-V / Windows Sandbox | Not supported | Not supported | Native | Windows-only; see windows-hyperv-sandbox.md |

## Effective Network Isolation

| Technology | Offline Mode | User-mode / SLIRP | Host-only / Bridged | Egress Control Owner |
|---|---|---|---|---|
| QEMU | `-nic none` | `-nic user,restrict=on` (no privileges) | TAP bridge (requires NET_ADMIN) | QEMU process / host bridge |
| Firecracker | omit NIC | not built-in (host netns + TAP) | host bridge (operator) | host netns + iptables/nftables |
| Lima | n/a | `user-v2` (SLIRP, NAT egress) | `host` (iptables REJECT), `bridged` | host (guest root cannot bypass) |
| Incus | omit NIC | n/a (host veth/bridge) | `bridged`/`routed` with mac/ipv4/ipv6 filtering | host nftables (guest root cannot bypass) |
| Colima | n/a | `--network=user-v2` (SLIRP, NAT egress) | `host`/`bridged` (Lima-managed) | host (Lima) |
| Docker/Podman | `--network=none` | default bridge (NAT) | host networking (avoid) | host daemon / firewall |
| Hyper-V | `Private` switch | n/a | `Internal` (host only), `External` (bridged) | host switch + Windows Filtering Platform |
| Windows Sandbox | `Networking=Disable` | default NAT (host-equivalent) | n/a | host (no guest override) |

Rule: prefer the offline or user-mode option for routine sandbox work; bridged/external
requires explicit operator approval.

## Shares and Mounts

| Technology | Default Share Behavior | Safe Configuration | Risk |
|---|---|---|---|
| QEMU | none unless virtfs/virtio-fs configured | `virtio-fs`/`9p` with `security_model=mapped-xattr`, `readonly` | whole-home or root mount if misconfigured |
| Firecracker | none (block device rootfs) | read-only ext4/squashfs root; scoped virtio-fs with mapping | host directory passthrough |
| Lima | mounts `~` writable by default | `--mount-none` + explicit `mounts:` with `writable: false` | default home mount |
| Incus | none unless `disk`/`fs` device added | `disk` with `shift=true`, `readonly: true`; `security.idmap.isolated` | privileged profile, whole-home mount |
| Colima | inherits Lima default (`~` writable) | explicit `mounts:` + `mountType: virtiofs/9p` | empty mount list → home mount |
| Docker/Podman | bind mounts explicit | read-only binds, scoped paths, no host `/` or home | `-v /:/host`, socket exposure |
| Hyper-V | none unless SMB/share configured | read-only SMB share, scoped path, dedicated account | host drive pass-through, whole profile |
| Windows Sandbox | none unless `MappedFolders` configured | `ReadOnly=true`, scoped host folder | writable host folder mapping |

Rule: mount only required paths; never host root or entire home; exclude `.git` and
credential stores unless explicitly needed (read-only).

## Sockets and Secrets

| Technology | Credential Surface | Guidance |
|---|---|---|
| QEMU | no host socket by default; virtio-serial/console only | do not forward SSH agent or API sockets via virtio-serial |
| Firecracker | API socket (`--api-sock`) is control plane only | keep socket 0600, operator-owned, outside chroot; no credential injection into guest |
| Lima | SSH key pair per instance; no host agent forwarding | do not add host SSH keys to guest `authorized_keys`; no host sockets mounted |
| Incus | daemon Unix socket `/var/lib/incus/unix.socket` (root) | keep management socket/credentials outside workload; use `incus config trust add` certs |
| Colima | per-profile SSH keys; Docker socket inside VM | use rootless containerd (`nerdctl`); do not expose host Docker socket |
| Docker/Podman | daemon socket (`/var/run/docker.sock`) | never mount runtime socket into sandbox; rootless daemon preferred |
| Hyper-V | no host socket in guest by default | do not expose `vmms` RPC/vmswitch; Credential Guard (VBS) in guest |
| Windows Sandbox | no persistent state; no sockets | disable clipboard/printer/audio redirection unless needed |

Rule: do not forward host environment or credential set; supply only named values
through the approved mechanism; keep management sockets/credentials outside workload.

## Privilege Model

| Technology | Host Privilege Needed | Guest Privilege | Key Control |
|---|---|---|---|
| QEMU | none for user-mode; device groups for KVM | non-root workload user | `--sandbox on` (seccomp), SELinux/AppArmor, cgroups |
| Firecracker | jailer as root (mknod/chroot); VM runs as `--uid`/`--gid` | non-root | jailer chroot, cgroups, seccomp, namespaces |
| Lima | none for `user-v2`/`shared`; sudo for `host`/`bridged` | `lima` user (UID 1000); use dedicated non-root | host iptables REJECT (guest root cannot bypass) |
| Incus | daemon root; client via TLS/Unix socket | unprivileged container (user ns); VM as `incus` user | `security.idmap.isolated`, AppArmor/seccomp, NIC filtering |
| Colima | host user (no root daemon) | `lima` user; rootless containerd preferred | Lima network modes; rootless runtime |
| Docker/Podman | rootless preferred; rootful daemon possible | non-root workload user | user ns, cap-drop ALL, no-new-privileges, seccomp |
| Hyper-V | host admin for VM lifecycle | guest non-admin; VMWP as SYSTEM | VBS/HVCI, Secure Boot, TPM, resource limits |
| Windows Sandbox | host admin to launch | standard user inside | hypervisor isolation; disable VGpu/network/redirection |

Rule: prefer rootless/unprivileged runtimes and non-root workload users; a rootful
daemon does not imply a privileged task.

## Cleanup Preflight

| Technology | Remove (task-created only) | Do NOT Remove |
|---|---|---|
| QEMU | disk images, snapshots, TAP interfaces, fd-passed FDs, cgroups | shared storage pools, unrelated VMs |
| Firecracker | chroot, TAP, netns, cgroup, API socket, log, disk images | shared containerd/container state |
| Lima | instance, disks, SSH keys (`limactl delete`) | network daemons while in use, shared storage |
| Incus | instance, root disk, NICs (`incus delete`) | shared storage pools, profiles/images in use |
| Colima | VM, disks, SSH keys (`colima delete`) | shared Lima network daemons, profiles in use |
| Docker/Podman | task containers, networks, volumes created for task | shared images, volumes, registries |
| Hyper-V | task VMs, checkpoints, differencing disks, switches, NATs | shared infrastructure, host VMSwitch |
| Windows Sandbox | automatic on close | n/a |

Rule: remove only temporary resources created for this task; never broad prune
against shared state.

## Selection Guidance

1. Identify host platform and operator-approved runtime; reuse unchanged boundary.
2. Prefer container (Docker/Podman rootless) for routine approved work; escalate to
   VM (QEMU/Firecracker/Incus/Lima/Colima/Hyper-V) only for stronger isolation
   or platform requirements assigned by the operator.
3. Apply mandatory boundaries from SKILL.md regardless of technology.
4. Verify launch configuration and trusted runtime evidence proportionally; do
   not claim absolute isolation or continuous egress containment.
5. Remove only task-created resources after verification.
