# Existing LXC and LXD Sandboxes

Reuse only an operator-approved unprivileged sandbox profile. This is
scoped guidance, not a recipe to turn an arbitrary system container into
an execution sandbox or to reconfigure a host daemon.

## Check the Workload Boundary Once

- Confirm the selected instance/profile, image identity, permitted user,
  mount set, network mode, and limits from targeted runtime metadata.
- Keep LXD `security.privileged` disabled and preserve configured user-ID
  isolation. Do not enable nesting or alter raw runtime policy for a test.
- Require the same workload controls as the core container profile:
  empty Linux capability sets, no-new-privileges, no host devices/sockets,
  minimum mounts, and no whole home/root exposure.
- An unprivileged system container alone does not establish that its
  workload dropped all capabilities or cannot gain new privileges.
- If a general-purpose system-container profile cannot meet these
  requirements, use an existing conforming OCI sandbox instead. Do not
  silently relax the requirements or build a new nested runtime.
- Apply [Filesystem mounts](filesystem-git-caches.md#filesystem-mounts) and [Git protection](filesystem-git-caches.md#git-protection) to the profile's mounts.
- Do not attach a host bridge/NIC or broaden network access merely to
  resolve a package install failure. Select the approved fetch mode.
- Preserve AppArmor/seccomp restrictions and the configured ID mapping.
  Do not disable protections to make an image boot.
- Apply [credential and socket boundaries](../SKILL.md#mandatory-boundaries) to LXD/LXC management access.

## Reuse and Cleanup

- Use targeted configuration evidence rather than a host-wide firewall,
  storage, or kernel audit. Recheck only changed exposure — see
  [Sandbox Security](../SKILL.md) (launch configuration and trusted
  runtime-evidence checks).
- Use the existing lifecycle workflow for task instances. Delete only
  instances and storage created for the task, after required outputs are
  reviewed and preserved — see [Sandbox Security](../SKILL.md) and
  [Caches and outputs](filesystem-git-caches.md#caches-outputs).
- Treat a runtime limitation as a limitation of that execution option;
  continue safe inspection or use another already approved boundary.

## Targeted Read-Only Inspection

For the named LXC container or LXD instance, compare the effective ID
mapping, privileges, security profiles, mounts, and network settings against
the approved launch record. Account for the applicable profile or config
inheritance. Review only required settings; do not attach to the guest as
part of configuration review.

## Sources

- [LXD security](https://canonical.com/lxd/docs/latest/explanation/security/)
- [LXC container configuration](https://linuxcontainers.org/lxc/manpages/man5/lxc.container.conf.5.html)
