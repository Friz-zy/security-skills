# Windows Hyper-V and Windows Sandbox

Reuse only an operator-approved Hyper-V VM configuration or Windows Sandbox
`.wsb` file. This reference covers security-relevant configuration for using
Windows hypervisor-based isolation as a sandbox boundary on Windows hosts.

## Windows Sandbox (`.wsb` Configuration)

Windows Sandbox is a lightweight, ephemeral Windows environment using
hypervisor-based isolation. It is configured via a `.wsb` XML file.

### Security Boundary Checklist

- **Use a minimal `.wsb` configuration** — only required elements.
- **Enable `<VGpu>Disable</VGpu>`** unless GPU acceleration is explicitly
  required. Reduces attack surface.
- **Map folders read-only** via `<MappedFolders><MappedFolder><ReadOnly>true</ReadOnly>`.
  See [Filesystem mounts](filesystem-git-caches.md#filesystem-mounts) for exceptions requiring writes.
- **Use `<LogonCommand>`** for deterministic initialization; do not rely on
  manual setup.
- **Networking:** Use `<Networking>Disable</Networking>` for offline workloads.
  Do not treat `Default` as an egress restriction.
- **No nested virtualization:** `<EnableNestedVirtualization>false</EnableNestedVirtualization>`
  (default) unless approved.

### Minimal `.wsb` Template

```xml
<Configuration>
  <VGpu>Disable</VGpu>
  <Networking>Disable</Networking>
  <MappedFolders>
    <MappedFolder>
      <HostFolder>C:\path\to\workspace</HostFolder>
      <ReadOnly>true</ReadOnly>
      <SandboxFolder>C:\workspace</SandboxFolder>
    </MappedFolder>
  </MappedFolders>
  <LogonCommand>
    <Command>C:\workspace\init.cmd</Command>
  </LogonCommand>
  <EnableNestedVirtualization>false</EnableNestedVirtualization>
  <ProtectedClient>false</ProtectedClient>
  <PrinterRedirection>false</PrinterRedirection>
  <ClipboardRedirection>false</ClipboardRedirection>
  <AudioInputRedirection>false</AudioInputRedirection>
  <VideoInputRedirection>false</VideoInputRedirection>
</Configuration>
```

### `.wsb` Element Reference

| Element | Values | Security Impact |
|---------|--------|-----------------|
| `VGpu` | `Enable` \| `Disable` | `Disable` reduces GPU driver attack surface |
| `Networking` | `Enable` \| `Disable` \| `Default` | `Disable` = fully offline; `Default` = host virtual switch (NAT) |
| `MappedFolders/MappedFolder/ReadOnly` | `true` \| `false` | `true` prevents guest writes to host |
| `MappedFolders/MappedFolder/SandboxFolder` | Path | Controls guest mount point; use non-profile path |
| `LogonCommand/Command` | Command | Runs at logon; use for hardened setup |
| `EnableNestedVirtualization` | `true` \| `false` | `false` prevents VM-in-VM |
| `ProtectedClient` | `true` \| `false` | `true` = enhanced sign-in security (Win 11) |
| `PrinterRedirection` | `true` \| `false` | `false` reduces device attack surface |
| `ClipboardRedirection` | `true` \| `false` | `false` prevents data leakage |
| `AudioInputRedirection` | `true` \| `false` | `false` |
| `VideoInputRedirection` | `true` \| `false` | `false` |

### Launch

```powershell
# Validate .wsb syntax
[xml](Get-Content sandbox.wsb)

# Launch
WindowsSandbox.exe sandbox.wsb
```

## Hyper-V Virtual Machines (Full VMs)

For persistent or configurable VM workloads, use Hyper-V directly via
PowerShell or the Host Compute Service (HCS) API.

### Security Boundary Checklist

- **Use Generation 2 VMs** with UEFI firmware and Secure Boot enabled.
- **Enable VBS (Virtualization-Based Security)** and HVCI (Hypervisor-
  Protected Code Integrity) on the host; VM inherits protections.
- **Use Shielded VMs** (requires guarded fabric) for encrypted state and
  attestation when available.
- **Networking:** Use a dedicated virtual switch (`New-VMSwitch -SwitchType Internal`
  or `Private`). `Private` = no host/LAN access. `Internal` = host only.
  Do not use `External` (bridged) unless operator-approved.
- **Disable unnecessary integration services** (Guest Services, Heartbeat,
  Key-Value Pair Exchange, Shutdown, Time Synchronization, VSS) unless
  required.
- **Use `Set-VMProcessor -EnableHostResourceProtection $true`** to prevent
  guest CPU DoS.
- **Apply memory/CPU limits** (`Set-VMMemory -DynamicMemoryEnabled $false`,
  `Set-VMProcessor -Count <n> -Reserve <min> -Limit <max>`).
- **Use differencing disks** for ephemeral workloads; parent disk read-only.
- **Enable TPM** (`Enable-VMTPM`) for measured boot and key protection.
- **Keep Hyper-V management tools (PowerShell, WMI, HCS) outside the workload.**
  Do not expose `vmms` RPC or `vmswitch` to the guest.

### Network Isolation (Host-Side)

```powershell
# Private switch: no host, no LAN, no internet
New-VMSwitch -Name "SandboxPrivate" -SwitchType Private

# Internal switch: host only, no LAN/internet
New-VMSwitch -Name "SandboxInternal" -SwitchType Internal
# Host-side: no NAT/forwarding configured = no egress

# If NAT required (authorized):
New-NetNat -Name "SandboxNAT" -InternalIPInterfaceAddressPrefix "192.168.100.0/24"
# Apply only to Internal switch; Private cannot reach NAT.
```

**Host-side switch configuration enforces isolation.** Guest administrator
cannot change the virtual switch type or host firewall/NAT rules.

### Mounts and File Sharing

- **Preferred:** SMB share from host to guest over the virtual network
  (Internal/Private switch). Use read-only share, scoped path, dedicated
  service account.
- **Alternative:** Enhanced Session Mode (RDP-based) for file copy; disable
  unless needed (`Set-VM -EnhancedSessionTransportType HvSocket`).
- **Never** use host drive pass-through or whole-profile mapping — see
  [Filesystem mounts](filesystem-git-caches.md#filesystem-mounts).
- **Guest-to-host:** No direct filesystem access unless SMB/share configured.

### Identity and Privilege

- Hyper-V VMs run as `SYSTEM` (VMWP process) with a per-VM security
  descriptor (SID). The host administrator manages VMs; the guest
  administrator is separate.
- Use `RunAs` / scheduled tasks for VM lifecycle; do not run workload
  commands as host admin.
- Inside the guest: run workload as non-admin user. Use Group Policy to
  restrict local admin rights.
- Credentials: Use Windows Credential Guard (VBS) inside the guest where configured.

### Preflight Checks (Host)

- [ ] Hyper-V role installed, VBS/HVCI enabled
- [ ] Generation 2 VM, UEFI + Secure Boot + TPM enabled
- [ ] Virtual switch: `Private` (offline) or `Internal` (host-only) per
  authorized profile. No `External` unless approved.
- [ ] No NAT/forwarding on `Private`; NAT on `Internal` only if egress
  explicitly authorized
- [ ] Integration services: only required ones enabled
- [ ] Resource limits: static memory, CPU count, host resource protection
- [ ] Differencing disk or ephemeral disk configured
- [ ] Management tools (PowerShell/HCS) not exposed to guest
- [ ] Shielded VM / guarded fabric if attestation required

### Preflight Checks (Guest)

- [ ] Workload runs as non-admin user
- [ ] Windows Defender Application Control / AppLocker configured
- [ ] Credential Guard (VBS) enabled
- [ ] Check [Git protection](filesystem-git-caches.md#git-protection) and [credential boundaries](../SKILL.md#mandatory-boundaries).
- [ ] Network: only authorized switch reachable; test `Test-NetConnection`
- [ ] SMB share (if used): read-only, scoped, dedicated account

## Container-in-VM (Windows Containers on Hyper-V)

Hyper-V can run Windows containers (process-isolated or Hyper-V isolated).
Hyper-V isolated containers run each container in a lightweight utility VM.

- **Prefer Hyper-V isolation** (`--isolation=hyperv`) for stronger boundary.
- Process-isolated containers share the host kernel; not a security boundary
  for untrusted code.
- Check the guest container network and the Hyper-V virtual switch separately.

## Cleanup

Windows Sandbox discards guest state on close, not writes to mapped host folders.
For Hyper-V, follow [Caches and outputs](filesystem-git-caches.md#caches-outputs) and track VM registrations,
disks, switches, and NAT objects separately.

## Targeted Read-Only Inspection

For the named Windows Sandbox `.wsb` file, compare mapped-folder access,
networking, and redirection with the approved settings. For the named Hyper-V
VM, check attached media, the assigned virtual switch, integration services,
and access to any specific share it uses. Do not start a guest or probe
connectivity as part of this review. Configuration is not proof of enforcement.

## Sources

- [Windows Sandbox Configuration](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-configure-using-wsb-file)
- [Windows Sandbox .wsb Schema](https://github.com/microsoft/windows-sandbox/blob/master/Folding%20In%20Sandbox/install_folding_sandbox_on_host.ps1)
- [Hyper-V PowerShell Module](https://learn.microsoft.com/en-us/powershell/module/hyper-v/)
- [Host Compute Service (HCS) Overview](https://learn.microsoft.com/en-us/virtualization/api/hcs/overview)
- [Host Compute Network (HCN) API](https://learn.microsoft.com/en-us/virtualization/api/hcn/reference/hcnquerynetworkproperties)
- [Windows Hypervisor Platform](https://learn.microsoft.com/en-us/virtualization/api/hypervisor-platform/funcs/whvgetcapability)
- [VM guest images](vm-guest-images.md)
