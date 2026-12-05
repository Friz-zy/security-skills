# Official Distribution Image Installation

- Use configured official distribution repositories with native signature and package-integrity checks. Apply the current Core/Supply Chain policy for version selection rather than inventing a second cooldown here.
- Container-local UID 0 is permitted for a bounded image installation when required by the package manager. Retain all capability dropping, no-new-privileges, and host-isolation rules; use no writable host roots.
- Maintainer scripts are code execution, including when networking is needed. Do not describe that installation as a data-only download.
- If installation cannot work with these controls, prefer a prepared approved image or a separately approved image-build workflow that meets the required boundary. Do not silently add capabilities or use privileged mode.
- Return to a non-root workload without registry credentials for later tests.
- Host/user-wide package installation needs explicit authorization that names that target environment; reuse a valid scoped approval for it instead of asking again.
- A container installation failure does not authorize host installation.