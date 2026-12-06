# Acquire and Verify VM Guest Images

Use this procedure for guest media you supply to an approved sandbox. A verified
artifact is not proof of guest isolation or permission to boot it.

## 1. Select the guest and acquisition source

Choose the guest release, architecture, and format for the approved runtime and
boot mode. Use the actual publisher or catalog for that artifact, not a generic
image name or a mutable alias alone. Select a specific published build from the
source below. A moving index helps discovery but does not pin the selected file.

| Platform | What to select | Official source or resolution guide |
|---|---|---|
| QEMU | Installer ISO or compatible prebuilt disk. Select a separate kernel only for direct kernel boot. | [Ubuntu installer ISOs](https://releases.ubuntu.com/), [Debian installer ISOs](https://www.debian.org/distrib/), [Ubuntu cloud images](https://cloud-images.ubuntu.com/), [Debian cloud images](https://cloud.debian.org/images/cloud/) |
| Firecracker | Compatible guest kernel and root filesystem for the selected architecture; verify both. | [Firecracker Getting Started](https://github.com/firecracker-microvm/firecracker/blob/main/docs/getting-started.md) |
| Lima | Resolve the effective template and overrides to the actual selected image location for the architecture. | [Lima templates](https://lima-vm.io/docs/templates/); verify against the resolved image publisher |
| Colima | Resolve the selected profile and backend to the actual guest image source delegated to Lima; do not infer it from the workload's container image. | [Colima project documentation](https://github.com/abiosoft/colima); verify against the resolved guest image publisher |
| Incus | Select the configured remote, image type (VM or container), and architecture. The catalog packager is not necessarily the guest distribution publisher. | [Linux Containers image catalog](https://images.linuxcontainers.org/), [Incus image handling](https://linuxcontainers.org/incus/docs/main/howto/images_manage/) |
| Hyper-V | Installer ISO or compatible prebuilt virtual disk for the selected VM generation. No separate kernel for normal ISO or disk boot. | [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/) for Windows; Ubuntu and Debian cloud-image indexes above for compatible Linux disks |
| Windows Sandbox | Host-managed Windows guest; no separately downloaded guest image to select or verify. | [Microsoft Windows Sandbox overview](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-overview) |

## 2. Establish the expected identity and integrity

Use the authoritative metadata for the exact artifact and architecture. If the
publisher supplies signed checksums, authenticate the checksum file before using
it. Verify the signature against a trusted publisher key obtained or confirmed
through the publisher's documented trust channel, not merely a key bundled with
the download. If signed checksums are not published, use the publisher's other
authenticated integrity metadata where available; do not claim signature
verification. For Incus, use the configured remote's native image identity and
verification mechanism, not an OCI manifest digest or a hash of an arbitrary
component file. Windows Sandbox goes directly to the platform reference in step 4.

## 3. Stage as data and verify the bytes

Fetch only the selected artifacts and required verification metadata into
isolated, task-owned staging using an approved
[data-only acquisition profile](fetch-artifacts.md). Do not run installers,
mount guest media, or start a guest during acquisition. If a download is packaged
or compressed, verify the published object as documented; prepare boot media
separately and keep it tied to that verified input.

Compare like-for-like: check the received bytes against the trusted expectation
for that exact file, or use the catalog's native verification for a catalog
image. Stop on any mismatch, invalid signature, unresolved required identity, or
lack of usable integrity evidence for newly acquired media. Do not retry by
substituting a new expected value. A digest calculated only after download does
not independently authenticate the first fetch.

## 4. Use the verified local input; boot separately

Hand off only the verified local media or pinned local catalog image. Do not
let launch resolve a moving alias, refetch the artifact, or substitute another
file. Keep the verified base unchanged and use task-owned writable media if
needed. OCI image identity rules do not apply to VM disks, ISOs, kernels, or
root filesystems merely because they contain a container runtime.

Boot is a separate execution phase. Use the applicable platform reference for
launch and isolation: [QEMU](qemu.md), [Firecracker](firecracker.md),
[Lima](lima.md), [Colima](colima.md), [Incus](incus.md), or
[Hyper-V and Windows Sandbox](windows-hyperv-sandbox.md).

## Targeted Read-Only Inspection

Check only the named, staged media and any required local backing files.
Compare observed identifiers with the trusted expectations from steps 2 and
3. Then confirm that the named VM or profile references those exact local
inputs. Do not query a remote catalog, mount media, or boot as part of this
check. Format and architecture metadata do not establish integrity.

## Sources

- [Ubuntu installer ISOs](https://releases.ubuntu.com/)
- [Debian installer ISOs](https://www.debian.org/distrib/)
- [Ubuntu cloud images](https://cloud-images.ubuntu.com/)
- [Debian cloud images](https://cloud.debian.org/images/cloud/)
- [Firecracker Getting Started](https://github.com/firecracker-microvm/firecracker/blob/main/docs/getting-started.md)
- [Lima templates](https://lima-vm.io/docs/templates/)
- [Colima project documentation](https://github.com/abiosoft/colima)
- [Linux Containers image catalog](https://images.linuxcontainers.org/)
- [Incus image handling](https://linuxcontainers.org/incus/docs/main/howto/images_manage/)
- [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/)
- [Microsoft Windows Sandbox overview](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-overview)
