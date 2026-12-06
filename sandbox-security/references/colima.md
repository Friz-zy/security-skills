# Colima Container Runtime VMs

Reuse only an operator-approved Colima profile and Lima template. Colima
wraps Lima VMs to provide Docker, containerd, and Kubernetes runtimes on
macOS and Linux. This reference covers security-relevant configuration for
using Colima as a sandbox boundary.

## Security Boundary Checklist

- Select VM type per platform: `qemu` (Linux, macOS fallback), `vz`
  (macOS 13+ Virtualization.framework), `krunkit` (Apple Silicon; verify the
  installed krunkit/Lima prerequisites per the linked upstream docs rather
  than assuming a fixed macOS version). `vz`/`krunkit` use Apple's hypervisor;
  `qemu` uses KVM/HVF/TCG.
- **Prefer `vz` on macOS 13+** for tighter integration and no QEMU TCG
  attack surface. `krunkit` is newer and GPU-focused; evaluate maturity
  for non-AI workloads.
- Set `mountType: "virtiofs"` (macOS 13+ with `vmType: "vz"`; `krunkit`
  per linked upstream prerequisites) or `"9p"`/`"sshfs"` for file sharing.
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

- Colima's default `mounts: []` requests a writable home share; it does not
  mean no mounts. Use `mounts: null` for a no-share profile, or list only the
  required shares. Check the effective VM mount set after defaults and launch
  overrides, before introducing inputs. The profile alone does not prove which
  shares are active or that the host enforces read-only access.
- Explicit `--mount=...` CLI flags override the config file.
- Overlapping mounts are rejected (Lima limitation).
- `9p` securityModel: `none` (default since Lima v0.13), `mapped-xattr`,
  `mapped-file`. Avoid `passthrough` (incompatible with symlinks).
- `9p` cache policy defaults: `fscache` for non-writable mounts,
  `mmap` for writable mounts. `virtiofs` has no configurable cache policy
  (Lima `Virtiofs` struct only exposes `queueSize`).
- **krunkit + virtiofs read-only caveat:** When `vmType: "krunkit"` and
  `mountType: "virtiofs"`, virtiofs mounts cannot be enforced to be read-only,
  even when `writable: false` is set, as the guest may remount them in writable
  mode. If read-only enforcement is required, the share must be independently
  enforced read-only at the host boundary, or use no live share and staged
  inputs. Container-layer read-only rootfs and unverified alternatives are not
  substitutes for host share protection.

## Networking

Verify the approved profile at both the Colima VM and container layers;
do not infer reachability or egress denial from a Lima network name.

## Identity and Privilege

- Colima CLI runs as host user. Lima VM runs as host user (QEMU/VZ/Krunkit).
- Inside the VM: default user `lima` (UID 1000). Docker daemon runs as
  root; containerd runs rootless when configured via `--runtime containerd`.
- **Use `colima nerdctl` (containerd) for rootless containers.** Docker
  inside the VM is rootful and does not provide user-namespace isolation
  by default.
- SSH access: `colima ssh` uses per-profile SSH keys. Do not add host
  keys to guest `authorized_keys`.
- Colima daemon (`colima start` background) runs as host user; no root
  daemon required for `qemu`/`vz`/`krunkit`.

## Preflight Checks (Host)

- [ ] Colima version current; `colima version` shows expected runtime
- [ ] Profile `mounts` explicit: `null` for no shares, or scoped explicit list for necessary shares; reject `[]` (writable home assumption); verify effective mounts — see [Mount Configuration](#mount-configuration)
- [ ] `mountType` selected: `virtiofs` (macOS 13+ vz; krunkit per linked upstream prerequisites) or `9p`/`sshfs`
- [ ] Effective VM network matches the authorized profile
- [ ] `--runtime containerd` selected for rootless containers
- [ ] `--kubernetes=false` (default) unless approved
- [ ] `nestedVirtualization: false` unless approved (M3+/macOS 15+/vz; krunkit per linked upstream prerequisites)
- [ ] `vmType` appropriate for platform (`vz` on macOS 13+,
  `qemu` on Linux; `krunkit` per linked upstream prerequisites)
- [ ] Disk image local file (Colima validates: no remote URLs)

## Preflight Checks (Guest)

- [ ] Workload runs via `colima nerdctl` (rootless containerd) or
  rootless Podman/Docker inside VM
- [ ] Check [Git protection](filesystem-git-caches.md#git-protection) and [credential boundaries](../SKILL.md#mandatory-boundaries) at both mount layers.
- [ ] Container runtime configured rootless (verify: `nerdctl info` shows
  `rootless: true`)
- [ ] Network mode effective: `colima status` shows correct Lima network
- [ ] Mounts effective: `colima ssh -- mount | grep 9p` or `virtiofs` — see [Mount Configuration](#mount-configuration)

## Container-in-VM

Colima's primary purpose is running containers inside the Lima VM. The
container isolation boundary is **inside** the VM. Apply container sandbox
rules (linux-containers.md) inside the guest:

- Use `colima nerdctl` (rootless containerd) for rootless containers with
  dropped capabilities.
- If using Docker inside VM: enable user-namespace remap (`userns-remap`)
  and rootless mode; does not replace VM boundary.

## Cleanup

Use the profile lifecycle (`colima stop` / `colima delete`) subject to
[Caches and outputs](filesystem-git-caches.md#caches-outputs).

## Targeted Read-Only Inspection

For the named Colima profile, compare the effective VM type, host shares,
network mode, and selected container runtime with the approved launch record.
Check only required fields and account for inherited defaults. Runtime selection
does not establish workload privileges or prove isolation.

## Sources

- [Configuration](https://colima.run/docs/configuration/)
- [Colima Mount Translation](https://github.com/abiosoft/colima/blob/main/environment/vm/lima/yaml.go)
- [Colima FAQ - Containerd Config](https://github.com/abiosoft/colima/blob/main/docs/FAQ.md)
- [Colima README - Runtimes](https://github.com/abiosoft/colima/blob/main/README.md)
- [Lima Mount Configuration (virtiofs, 9p, sshfs)](https://github.com/lima-vm/lima/blob/master/website/content/en/docs/config/mount.md)
- [Lima VM Types](https://lima-vm.io/docs/config/vmtype/)
- [Lima krunkit VM Type - read-only virtiofs caveat](https://lima-vm.io/docs/config/vmtype/krunkit/)
- [VM guest images](vm-guest-images.md)
