# Colima Container Runtime VMs

Reuse only an operator-approved Colima profile and Lima template. Colima
wraps Lima VMs to provide Docker, containerd, and Kubernetes runtimes on
macOS and Linux. This reference covers security-relevant configuration for
using Colima as a sandbox boundary.

## Security Boundary Checklist

- **Start with `--mount=type=bind,source=/path/to/workspace,target=/workspace,readonly`**
  or equivalent explicit mounts. **Avoid the default** (empty mount list
  mounts `~` writable at `~`).
- Select VM type per platform: `qemu` (Linux, macOS fallback), `vz`
  (macOS 13+ Virtualization.framework), `krunkit` (Apple Silicon macOS 13+).
  `vz`/`krunkit` use Apple's hypervisor; `qemu` uses KVM/HVF/TCG.
- **Prefer `vz` on macOS 13+** for tighter integration and no QEMU TCG
  attack surface. `krunkit` is lighter but less mature.
- Set `mountType: "virtiofs"` (macOS 13+) or `"9p"`/`"sshfs"` for file
  sharing. `virtiofs` requires `vmType: "vz"` or `"krunkit"`.
- Network: Colima uses Lima's managed networks. Select profile/network
  matching authorized mode (`user-v2`, `shared`, `host`, `bridged`).
- Disable Kubernetes unless explicitly required (`--kubernetes=false`).
- Use `--runtime containerd` for rootless containerd; Docker runs rootful
  inside the VM by default.
- Enable `nestedVirtualization: false` (default) unless the workload
  requires VM-in-VM and operator approves.

## Mount Configuration

Colima translates mounts into Lima YAML:

```yaml
# Colima config (~/.colima/<profile>/colima.yaml)
mounts:
- location: "/path/to/workspace"
  mountPoint: "/workspace"
  writable: false
mountType: "virtiofs"   # or "9p", "sshfs"
```

- Empty `mounts: []` → Lima mounts `~` writable (legacy behavior).
- Explicit `mounts: []` with `--mount=...` CLI flags overrides.
- Overlapping mounts are rejected (Lima limitation).
- `virtiofs` cache policy: `mmap` (writable) or `fscache` (read-only).
- `9p` securityModel: `none` (default), `mapped-xattr`, `mapped-file`.
  Avoid `passthrough`.

## Network Mode Selection (via Lima)

| Lima Mode | Colima Flag | Egress | Host Access | Privilege |
|-----------|-------------|--------|-------------|-----------|
| `user-v2` | `--network=user-v2` | Yes (NAT) | No direct | None |
| `shared` | `--network=shared` (default) | Yes (NAT) | Yes (gateway) | None (socket_vmnet) |
| `host` | `--network=host` | No (REJECT) | Host only | Root (sudo) |
| `bridged` | `--network=bridged` | Yes (LAN) | LAN | Root + bridge |

**Prefer `host` mode when internet egress must be blocked** (host-enforced
iptables REJECT; guest root cannot bypass). `user-v2` (user-mode SLIRP) and
`shared` (default) enable NAT egress. `bridged` requires operator approval.

## Identity and Privilege

- Colima CLI runs as host user. Lima VM runs as host user (QEMU/VZ/Krunkit).
- Inside the VM: default user `lima` (UID 1000). Docker daemon runs as
  root; containerd runs rootless when `containerd.system: false`.
- **Use `colima nerdctl` (containerd) for rootless containers.** Docker
  inside the VM is rootful and does not provide user-namespace isolation
  by default.
- SSH access: `colima ssh` uses per-profile SSH keys. Do not add host
  keys to guest `authorized_keys`.
- Colima daemon (`colima start` background) runs as host user; no root
  daemon required for `qemu`/`vz`/`krunkit`.

## Preflight Checks (Host)

- [ ] Colima version current; `colima version` shows expected runtime
- [ ] Profile `mounts` list explicit, no empty-list default home mount
- [ ] `mountType` selected: `virtiofs` (macOS 13+ vz/krunkit) or `9p`/`sshfs`
- [ ] Network mode matches authorized profile (`host` preferred to block egress)
- [ ] `--runtime containerd` selected for rootless containers
- [ ] `--kubernetes=false` (default) unless approved
- [ ] `nestedVirtualization: false` unless approved
- [ ] `vmType` appropriate for platform (`vz`/`krunkit` on macOS 13+,
  `qemu` on Linux)
- [ ] Disk image local file (Colima validates: no remote URLs)

## Preflight Checks (Guest)

- [ ] Workload runs via `colima nerdctl` (rootless containerd) or
  rootless Podman/Docker inside VM
- [ ] No host authentication sockets, credential stores, or `.git` mounted
- [ ] Container runtime configured rootless (verify: `nerdctl info` shows
  `rootless: true`)
- [ ] Network mode effective: `colima status` shows correct Lima network
- [ ] Mounts effective: `colima ssh -- mount | grep 9p` or `virtiofs`

## Container-in-VM

Colima's primary purpose is running containers inside the Lima VM. The
container isolation boundary is **inside** the VM. Apply container sandbox
rules (linux-containers.md) inside the guest:

- Use `colima nerdctl` (rootless containerd) → maps to
  `podman run --userns=keep-id --cap-drop=ALL ...` equivalents.
- If using Docker inside VM: enable user-namespace remap (`userns-remap`)
  and rootless mode; does not replace VM boundary.
- The VM's network mode (`user-v2`, `host`, etc.) governs **all** container
  egress/ingress. Container CNI cannot bypass host-enforced Lima network
  rules (iptables on `host` mode, SLIRP NAT on `user-v2`).

## Cleanup

- `colima stop` stops the VM; `colima delete` removes VM, disks, SSH keys.
- `colima delete --purge` also removes the profile directory.
- Lima network daemons stop automatically when last instance stops.
- Do not run `colima prune` or broad `nerdctl`/`docker` cleanup against
  shared state.

## Sources

- [Colima Config Struct](https://github.com/abiosoft/colima/blob/main/_autodocs/api-reference/limaconfig.md)
- [Colima Mount Translation](https://github.com/abiosoft/colima/blob/main/environment/vm/lima/yaml.go)
- [Colima ValidateConfig Rules](https://github.com/abiosoft/colima/blob/main/_autodocs/api-reference/configmanager.md)
- [Colima FAQ - Containerd Config](https://github.com/abiosoft/colima/blob/main/docs/FAQ.md)
- [Colima README - Containerd Runtime](https://github.com/abiosoft/colima/blob/main/README.md)