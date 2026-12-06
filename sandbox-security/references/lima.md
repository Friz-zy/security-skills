# Lima Virtual Machines

Reuse only an operator-approved Lima instance template or YAML configuration.
Lima manages a QEMU VM (or VZ/Krunkit on macOS) with automatic file sharing
and port forwarding. This reference covers security-relevant configuration for
using Lima as a sandbox boundary.

## Security Boundary Checklist

- **Start instances with `--mount-none`** when host filesystem access is not
  required. This disables the default home-directory mount.
- Use `mountType: "9p"` with `securityModel: "none"` (default since v0.13) or
  `mapped-xattr`/`mapped-file` for UID/GID mapping. Avoid `passthrough`
  (requires root).
- Mount only explicitly required paths via `mounts:` list. An empty list
  (`mounts: []`) declares no mounts in the user config, but a template or
  default may still supply a home share; start with `--mount-none` and verify
  effective mounts — see [Filesystem mounts](filesystem-git-caches.md#filesystem-mounts).
- Use `rosetta: false` unless x86_64 emulation on Apple Silicon is explicitly
  required.
- Enable `firmware: "uefi"` for Secure Boot path when available.
- Set `containerd: {system: false}` to run containerd rootless inside the VM.
- **krunkit + virtiofs read-only caveat:** When `vmType: "krunkit"` and
  `mountType: "virtiofs"`, virtiofs mounts cannot be enforced to be read-only,
  even when `writable: false` is set, as the guest may remount them in writable
  mode. If read-only enforcement is required, the share must be independently
  enforced read-only at the host boundary, or use no live share and staged
  inputs. Container-layer read-only rootfs and unverified alternatives are not
  substitutes for host share protection.

## Networking

Check the approved configuration against the upstream managed-network
documentation for the host and Lima version. Verify effective guest routes,
host reachability, and automatic port forwards as applicable; a network
label is not evidence of egress denial.

## Mount Configuration

```yaml
mountType: "9p"
mounts:
- location: "/path/to/workspace"
  mountPoint: "/workspace"
  writable: false
  9p:
    securityModel: "none"        # or "mapped-xattr" for chown support
    protocolVersion: "9p2000.L"
    msize: "128KiB"
    cache: "fscache"             # "mmap" for writable
```

- `writable: false` enforces read-only at the 9p layer.
- `securityModel: "none"` means no UID/GID mapping; files appear as the
  VM's default user (typically `lima` UID 1000). Use `mapped-xattr` when
  the guest must chown files persistently.
- Overlapping mounts are rejected by Lima (known limitation).

## Instance Template for Sandbox Work

```yaml
# ~/.lima/_templates/sandbox.yaml
vmType: "qemu"           # or "vz" on macOS 13+; "krunkit" per linked upstream prerequisites (Apple Silicon)
arch: "x86_64"
cpus: 2
memory: "2GiB"
disk: "20GiB"
mountType: "9p"
mounts: []               # no mounts declared here; templates may add a home share, so start with --mount-none and verify effective mounts
containerd:
  system: false          # rootless containerd
firmware: "uefi"
rosetta: false
provision:
- mode: system
  script: |
    #!/bin/bash
    # Harden guest: remove unnecessary packages, configure seccomp, etc.
```

Start with:
```bash
limactl start --mount-none template://sandbox
```

## Identity and Privilege

- Do not broaden existing `lima-privileged-net` sudo authorization.
- Inside the VM, the default user is `lima` (UID 1000). Run workloads as
  a dedicated non-root user, not as `lima`.
- SSH access: `lima shell` uses an SSH key pair generated per instance.
  Do not add host SSH keys to the guest `authorized_keys`.

## Preflight Checks (Host)

- [ ] Lima version ≥ 0.13 (default `securityModel: "none"`)
- [ ] `--mount-none` honored by the template
- [ ] Network mode selected matches authorized profile
- [ ] Effective `mounts` match [Filesystem mounts](filesystem-git-caches.md#filesystem-mounts)
- [ ] `containerd.system: false` (rootless inside VM)
- [ ] No `rosetta: true` unless explicitly required
- [ ] `firmware: "uefi"` when available
- [ ] `provision` scripts reviewed

## Preflight Checks (Guest)

- [ ] Guest user for workload is non-root (not `lima`, not `root`)
- [ ] Container runtime (containerd/Docker/Podman) runs rootless
- [ ] Check [Git protection](filesystem-git-caches.md#git-protection) and [credential boundaries](../SKILL.md#mandatory-boundaries).

## Container-in-VM

Lima VMs are commonly used to run Docker, Podman, containerd, or Kubernetes.
The container isolation boundary is **inside** the Lima VM. Apply the
[container sandbox rules](linux-containers.md) inside the guest; verify
the guest and host network boundaries separately.

## Cleanup

Use the instance lifecycle (`limactl delete <instance>`) subject to
[Caches and outputs](filesystem-git-caches.md#caches-outputs).

## Targeted Read-Only Inspection

Check that the exact approved instance is registered locally, without
starting it, using the [Lima list reference](https://lima-vm.io/docs/reference/limactl_list/):

```sh
limactl list --quiet -- "${LIMA_INSTANCE:?Set the approved instance name}"
```

This returns only the instance name; it says nothing about guest state or
isolation. For that named instance, compare effective host shares and network
settings with the approved launch record, including inherited defaults.

## Sources

- [Lima Mount Configuration](https://github.com/lima-vm/lima/blob/master/website/content/en/docs/config/mount.md)
- [Lima Managed Networks](https://github.com/lima-vm/lima/blob/master/website/content/en/docs/config/network/managed/linux.md)
- [Lima Host-side iptables for host-mode](https://github.com/lima-vm/lima/blob/master/cmd/lima-privileged-net/network_linux.go)
- [Lima Isolated Instance Example](https://github.com/lima-vm/lima/blob/master/website/content/en/docs/examples/ai.md)
- [Lima krunkit VM Type - read-only virtiofs caveat](https://lima-vm.io/docs/config/vmtype/krunkit/)
- [VM guest images](vm-guest-images.md)
