# C and C++ / Native Build Systems

Use for CMake, Meson, Autotools, Conan, vcpkg, Bazel, and native toolchains.

- Treat build configuration and dependency recipes as executable code, including
  configure-time actions. A configuration step is not necessarily a safe fetch.
- Review changed `FetchContent`, `ExternalProject`, custom commands, toolchain
  files, recipes, ports, overlays, repository rules, and binary downloads.
- Pin external source commits/releases and use supported native lock, baseline,
  checksum, or integrity state. Preserve the project's appropriate mechanism.
- Identify transitive native/system dependencies and the actual target platform;
  avoid equating an upstream source version with a distro package build.
- Run required third-party build/bootstrap code in the approved sandbox. Review
  downloaded scripts under Core's exact-reviewed-copy procedure before execution.
- Keep compiler/toolchain installation within the authorized isolated environment;
  host installation is a separate explicit approval.
- Use relevant existing compiler/static-analysis/tests; do not mark a change HIGH
  solely because it uses C/C++ or require a new fuzzing program for every build.
