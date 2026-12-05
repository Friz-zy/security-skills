# OS Packages and Container Images

Use for an actual OS-package operation, package-source change, or selected
container image. Reading a Dockerfile is not a host mutation or approval gate.

## OS packages

- Prefer an approved disposable image or isolated project environment.
  Host/system/user-wide installations require Core's explicit approval.
- Use authenticated official distribution repositories with native signature
  and integrity checks. Record changed package versions using native output.
- Do not apply application-registry age/lockfile rules to official Linux distro
  packages. A new repository, PPA, or signing trust root is a separate authority
  change; do not add one silently to make a package available.
- Distribution maintainer scripts execute code. Use the approved image-install
  boundary; allow container-local root only when needed, then use non-root for
  project execution. Do not grant host mounts, runtime sockets, or host secrets.
- Prefer offline execution after fetching; necessary network during installation
  is an explicit workload property, not a reason to require host firewall audits.
- Treat Homebrew taps, Winget manifests, Chocolatey packages, and downloaded
  installers according to their actual publisher/repository model. They do not
  inherit the official Linux-distribution exception merely by installing software.

## Images

- Check the expected publisher/source and selected immutable identity. Treat a
  changed base image as a dependency change. Review COPY scope, downloads,
  package sources, startup hooks, and secret persistence in layers/arguments.
- Use native manifest/image metadata; do not compare a local image config ID
  with an expected registry manifest digest as though they were the same hash.
- For an authorized test-only use of an existing local image, unknown optional
  provenance alone does not require another pull or a registry login. Record
  the gap, pin the actual local image used, and apply `sandbox-security`.
- Verify a project-specified source/digest before using that image. A concrete
  mismatch, release/production use, or new authority needs the relevant checks.
- Review OS packages and application packages separately. Use existing image
  scan/SBOM output when available; do not install a scanner or generate an SBOM
  for every local test unless the project or concrete task requires it.
- Image artifact checks belong here; runtime mounts, capabilities, namespaces,
  networking, and cleanup belong to `sandbox-security`.

## Distro advisories

Match findings to OS release, package build, and architecture. Backported fixes
mean an upstream version comparison alone may be misleading. Use only the
relevant distro source; do not download all vendors' datasets.

| System | Official source / data |
| --- | --- |
| Debian | [Security Tracker JSON](https://security-tracker.debian.org/tracker/data/json) |
| Ubuntu | [Security API documentation](https://ubuntu.com/security/api/docs) |
| Alpine | [SecDB](https://secdb.alpinelinux.org/) — select the actual release and repositories |
| RHEL family | [Red Hat CSAF/VEX](https://github.com/RedHatProductSecurity/security-data-guidelines/blob/main/docs/csaf-vex.md) — verify derivative/product coverage |
| SUSE/openSUSE | [SUSE CSAF](https://www.suse.com/support/security/csaf/) — verify product coverage |

Use an existing HTTP client and protected temporary/cache output. For example,
the Debian JSON can be fetched once per needed refresh and searched locally;
Alpine uses release-specific files such as `/v3.22/main.json`, with the actual
release substituted. Preserve source dates and report unsupported coverage.
