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
  (`mounts: []`) still mounts `~` writable unless `--mount-none` is used.
- Select network mode per task: `user-v2` (SLIRP user-mode, NAT egress, no
  direct host access), `shared` (NAT with port forwarding), `host` (isolated
  bridge, host-only, no internet), or `bridged` (external bridge, requires
  operator approval).
- **Prefer `host` mode** when internet egress must be blocked (host-enforced
  iptables REJECT). `user-v2` and `shared` enable NAT egress; `bridged`
  exposes the guest to the LAN.
- Use `rosetta: false` unless x86_64 emulation on Apple Silicon is explicitly
  required.
- Enable `firmware: "uefi"` for Secure Boot path when available.
- Set `containerd: {system: false}` to run containerd rootless inside the VM.

## Network Mode Comparison

| Mode | Host Access | Egress | Ingress | Privilege Required | Use Case |
|------|-------------|--------|---------|-------------------|----------|
| `user-v2` | No direct (port forwards only) | Yes (NAT) | Explicit port forwards only | None | General user-mode (NAT egress) |
| `shared` | Yes (via gateway) | Yes (NAT) | Port forwards | None (socket_vmnet on macOS) | General container workloads |
| `host` | Host only (INPUT) | No (REJECT) | Host services only | Root (iptables via `lima-privileged-net`) | Host-service integration, no internet |
| `bridged` | LAN | Yes | LAN | Root + host bridge | Operator-approved only |

**Critical:** The `host` mode inserts host-enforced iptables `REJECT` rules
on the FORWARD chain for the bridge. A root user **inside the guest cannot
remove these rules**. This provides host-controlled egress isolation.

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
vmType: "qemu"           # or "vz" on macOS 13+, "krunkit" on ARM macOS 13+
arch: "x86_64"
cpus: 2
memory: "2GiB"
disk: "20GiB"
mountType: "9p"
mounts: []               # empty + --mount-none at start = no host mounts
networks:
- lima: user-v2          # user-mode SLIRP, NAT egress; no direct host access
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

- The VM runs as the host user (no root required for `user-v2`, `shared`).
- `lima-privileged-net` (for `host`/`bridged` modes) runs via sudo; the
  sudoers rule is installed at `/etc/sudoers.d/lima`. Do not broaden it.
- Inside the VM, the default user is `lima` (UID 1000). Run workloads as
  a dedicated non-root user, not as `lima`.
- SSH access: `lima shell` uses an SSH key pair generated per instance.
  Do not add host SSH keys to the guest `authorized_keys`.

## Preflight Checks (Host)

- [ ] Lima version ≥ 0.13 (default `securityModel: "none"`)
- [ ] `--mount-none` honored by the template
- [ ] Network mode selected matches authorized profile
- [ ] `mounts` list contains only required paths, `writable: false` default
- [ ] `containerd.system: false` (rootless inside VM)
- [ ] No `rosetta: true` unless explicitly required
- [ ] `firmware: "uefi"` when available
- [ ] `provision` scripts reviewed; no credential injection

## Preflight Checks (Guest)

- [ ] Guest user for workload is non-root (not `lima`, not `root`)
- [ ] Container runtime (containerd/Docker/Podman) runs rootless
- [ ] No host authentication sockets or credential stores mounted
- [ ] `.git` directories not exposed (use `--mount-none` or explicit mounts)
- [ ] Network mode effective: `limactl show-ssh <instance>` shows correct mode

## Container-in-VM

Lima VMs are commonly used to run Docker, Podman, containerd, or Kubernetes.
The container isolation boundary is **inside** the Lima VM. Apply the
container sandbox rules (linux-containers.md) inside the guest. The VM's
network mode (`user-v2`, `host`, etc.) governs all container egress/ingress;
container CNI plugins cannot bypass the host-enforced bridge/iptables rules.

## Cleanup

- `limactl delete <instance>` removes the VM, disks, and SSH keys.
- `limactl delete --purge <instance>` also removes the instance directory.
- Network daemons (`lima-guestagent`, `socket_vmnet`, `lima-privileged-net`)
  stop automatically when the last instance using them stops.
- Do not run `limactl prune` or broad disk cleanup against shared storage.

## Sources

- [Lima Mount Configuration](https://github.com/lima-vm/lima/blob/master/website/content/en/docs/config/mount.md)
- [Lima Managed Networks](https://github.com/lima-vm/lima/blob/master/website/content/en/docs/config/network/managed/linux.md)
- [Lima Host-side iptables for host-mode](https://github.com/lima-vm/lima/blob/master/cmd/lima-privileged-net/network_linux.go)
- [Lima Isolated Instance Example](https://github.com/lima-vm/lima/blob/master/website/content/en/docs/examples/ai.md)