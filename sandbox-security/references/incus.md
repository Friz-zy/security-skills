# Incus Containers and Virtual Machines

Reuse only an operator-approved Incus profile and image. Incus manages both
system containers (unprivileged by default) and VMs (QEMU-backed) under a
single daemon. This reference covers security-relevant configuration for using
Incus as a sandbox boundary.

## Security Boundary Checklist

- **Use unprivileged containers only** (default). Unprivileged containers
  operate inside a user namespace; root in the container maps to an
  unprivileged host UID/GID.
- **Enable `security.idmap.isolated=true`** on the profile or instance to
  assign non-overlapping UID/GID maps per instance, preventing cross-container
  DoS via user-namespace exhaustion.
- **Never use `security.privileged=true`**. Privileged containers are not
  root-safe and allow host DoS and escape paths.
- Preserve configured AppArmor/seccomp profiles. Do not disable them to make
  an image boot.
- Keep `security.nesting=false` (default) unless the workload explicitly
  requires nested containers/VMs and the operator approves.
- Use the same workload controls as the core container profile: empty Linux
  capability sets, `no-new-privileges`, no host devices/sockets, minimum
  mounts, no whole home/root exposure.

## Network Mode Selection

| NIC Type | Backend | Isolation Property | Configuration |
|----------|---------|-------------------|---------------|
| `bridged` (container) | veth pair | Host kernel shared; MAC/IP spoofing preventable via `security.*_filtering` | Profile/instance NIC config |
| `bridged` (VM) | TAP → QEMU virtio-net | Separate kernel; host bridge enforcement | Profile/instance NIC config |
| `routed` | veth pair + host routing | Host acts as router; `rp_filter=1`, `accept_ra=0` on host veth | Profile/instance NIC config |
| `ipvlan` / `macvlan` | Host kernel | Parent interface exposure; requires operator approval | Profile/instance NIC config |
| `physical` | Pass-through | Direct device access; requires operator approval | Profile/instance NIC config |
| `none` | — | No network | Omit NIC device |

### Bridged NIC Security Features (Enable on Profile)

```yaml
devices:
  eth0:
    type: nic
    nictype: bridged
    parent: incusbr0
    security.mac_filtering: true
    security.ipv4_filtering: true
    security.ipv6_filtering: true
```

- `security.mac_filtering`: Prevents MAC spoofing.
- `security.ipv4_filtering`: Prevents IPv4 spoofing (ARP/NDP blocking,
  non-ARP/IPv4/IPv6 frames dropped). Enables `mac_filtering`.
- `security.ipv6_filtering`: Prevents IPv6 spoofing, blocks router
  advertisements. Enables `mac_filtering`.
- Implemented via nftables on the host. **Guest root cannot bypass.**

Override per instance:
```bash
incus config device override <instance> eth0 security.mac_filtering=true
```

### Routed NIC Security

- Host `veth` has `accept_ra=0` (no guest RA modifying host IPv6 routes).
- Host `rp_filter=1` (source address validation).
- Static routes added on host for container IPs.
- No bridge; no broadcast domain exposure.

## Mounts and File Sharing

- Use `disk` devices with `shift=true` (default for unprivileged) for
  UID/GID mapping on block-backed mounts.
- Use `fs` devices (virtio-fs / 9p) for VM file sharing with
  `security.mapped=true` (UID/GID mapping).
- Apply [Filesystem mounts](filesystem-git-caches.md#filesystem-mounts) and [Git protection](filesystem-git-caches.md#git-protection) to disk devices.
- Set `readonly: true` on devices when the workload must not write.
- Use instance-specific `security.idmap.isolated` to prevent UID/GID
  overlap across instances.

## Identity and Privilege

- Unprivileged containers: root → mapped UID (e.g., 1000000). Workload
  should run as non-root inside the container.
- VMs: QEMU runs as `incus` user (or configured daemon user). Guest kernel
  runs in its own PID/net namespace.
- Incus daemon runs as root; REST API over Unix socket (`/var/lib/incus/unix.socket`)
  or TLS. Apply [credential and socket boundaries](../SKILL.md#mandatory-boundaries) to this management plane.
- Use `incus config trust add` for client certificates; do not use the
  daemon's root token for workload tasks.

## Preflight Checks (Host)

- [ ] Incus daemon configured with unprivileged default (`security.privileged=false`)
- [ ] Profile has `security.idmap.isolated=true`
- [ ] Profile NIC has `security.mac_filtering`, `security.ipv4_filtering`,
  `security.ipv6_filtering` enabled (for bridged)
- [ ] No `security.nesting=true` unless approved
- [ ] AppArmor/seccomp profiles present and not disabled
- [ ] Mount devices: only required paths, `readonly` default, `shift=true`
- [ ] Image: operator-approved fingerprint, not `latest` tag
- [ ] Management socket (`/var/lib/incus/unix.socket`) permissions 0600,
  owned by operator/incus-admin group

## Preflight Checks (Guest - Container)

- [ ] Workload runs as non-root user
- [ ] Container `security.privileged` is false (verify: `incus config get <instance> security.privileged`)
- [ ] Capability set empty (verify: `incus config get <instance> security.syscalls`)

## Preflight Checks (Guest - VM)

- [ ] VM uses UEFI firmware with Secure Boot when available
- [ ] Guest kernel: virtio drivers, no legacy device emulation
- [ ] Guest workload runs as non-root
- [ ] TAP device FD passed to QEMU; no host bridge access unless `bridged`
  NIC with filtering enabled

## Container-in-VM (Incus VM hosting containers)

Incus VMs can run Docker/Podman/containerd inside the guest. The container
isolation boundary is **inside** the VM. Apply container sandbox rules
(linux-containers.md) inside the guest. The VM's NIC security features
(mac/IP filtering on bridged, routed mode restrictions) apply to all
container traffic at the host level; container CNI cannot bypass them.

## Cleanup

Use the instance lifecycle (`incus delete <instance>`) subject to
[Caches and outputs](filesystem-git-caches.md#caches-outputs), including for profiles and storage volumes.

## Targeted Read-Only Inspection

For the named instance in the approved project, check its recorded local
image identity and effective privilege, mount, and NIC settings. Include
relevant profile inheritance and instance overrides without dumping either
configuration. Use separate trusted evidence for runtime enforcement.

## Sources

- [Incus Security Explanation](https://github.com/lxc/incus/blob/main/doc/explanation/security.md)
- [Incus Bridged NIC Security](https://github.com/lxc/incus/blob/main/doc/explanation/security.md#bridged-nic-security)
- [Incus Routed NIC Security](https://github.com/lxc/incus/blob/main/doc/explanation/security.md#routed-nic-security)
- [Incus Container NIC veth vs VM TAP](https://github.com/lxc/incus/blob/main/internal/server/device/nic_bridged.go)
- [Incus Override NIC Security](https://github.com/lxc/incus/blob/main/doc/explanation/security.md#override-bridged-nic-security-settings-per-instance)
- [VM guest images](vm-guest-images.md)
