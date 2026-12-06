# Sandbox Platform Selection Navigator

Match the operator-approved runtime to a reference below. Use [Sandbox Security](../SKILL.md) for the selection workflow and mandatory controls.

## Linked technology matrix

| Technology | Supported hosts | Isolation type | Reference | Inspection Reference |
|---|---|---|---|---|
| Docker / Podman | Linux native; macOS/Windows via VM | Container | [Linux containers](linux-containers.md), [Desktop environments](desktop-environments.md) | [Linux containers — Targeted Read-Only Inspection](linux-containers.md#targeted-read-only-inspection), [Desktop environments — Targeted Read-Only Inspection](desktop-environments.md#targeted-read-only-inspection) |
| QEMU | Linux, macOS, Windows | VM | [QEMU](qemu.md) | [QEMU — Targeted Read-Only Inspection](qemu.md#targeted-read-only-inspection) |
| Firecracker | Linux only | MicroVM | [Firecracker](firecracker.md) | [Firecracker — Targeted Read-Only Inspection](firecracker.md#targeted-read-only-inspection) |
| Lima | macOS (primary); Linux; Windows via WSL2 | VM wrapper | [Lima](lima.md) | [Lima — Targeted Read-Only Inspection](lima.md#targeted-read-only-inspection) |
| Colima | macOS (primary); Linux | VM wrapper | [Colima](colima.md) | [Colima — Targeted Read-Only Inspection](colima.md#targeted-read-only-inspection) |
| Incus | Linux only | Container or VM | [Incus](incus.md) | [Incus — Targeted Read-Only Inspection](incus.md#targeted-read-only-inspection) |
| LXC / LXD | Linux only | Container | [LXC and LXD](lxc-lxd.md) | [LXC/LXD — Targeted Read-Only Inspection](lxc-lxd.md#targeted-read-only-inspection) |
| Hyper-V / Windows Sandbox | Windows only | VM / hypervisor sandbox | [Windows Hyper-V and Sandbox](windows-hyperv-sandbox.md) | [Windows Hyper-V/Sandbox — Targeted Read-Only Inspection](windows-hyperv-sandbox.md#targeted-read-only-inspection) |
| Kubernetes (approved namespace) | Cluster | Container | [Kubernetes](kubernetes.md) | [Kubernetes — Inspection](kubernetes.md) |

## Cross-Cutting Inspection References

| Concern | Reference |
|---|---|
| OCI Image Identity & Inspection | [Local Image Identity](local-image-identity.md#targeted-read-only-inspection) |
| VM Guest Media Verification | [VM Guest Images](vm-guest-images.md#targeted-read-only-inspection) |
| Filesystem Mounts & Git Protection | [Filesystem, Git, and Cache/Output Controls](filesystem-git-caches.md#targeted-read-only-inspection) |
| Private Registry Credentials | [Private Registries](private-registries.md) |

## Sources

Each platform reference includes its own Sources section with upstream documentation links.
