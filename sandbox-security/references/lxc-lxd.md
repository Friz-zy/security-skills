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
- Use non-root execution and read-only inputs/root where supported;
  keep necessary writes in dedicated task storage. Protect `.git`.
- Do not attach a host bridge/NIC or broaden network access merely to
  resolve a package install failure. Select the approved fetch mode.
- Preserve AppArmor/seccomp restrictions and the configured ID mapping.
  Do not disable protections to make an image boot.
- Keep LXD/LXC management credentials and control sockets outside the
  workload. Management access remains in the trusted control environment.

## Reuse and Cleanup

- Use targeted configuration evidence rather than a host-wide firewall,
  storage, or kernel audit. Recheck only changed exposure.
- Use the existing lifecycle workflow for task instances. Delete only
  instances and storage created for the task, after required outputs are
  reviewed and preserved.
- Treat a runtime limitation as a limitation of that execution option;
  continue safe inspection or use another already approved boundary.

## Sources

- [LXD security](https://canonical.com/lxd/docs/latest/explanation/security/)
- [LXC container configuration](https://linuxcontainers.org/lxc/manpages/man5/lxc.container.conf.5.html)
