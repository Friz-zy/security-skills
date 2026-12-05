# JVM: Java, Kotlin, and Scala

Use for Maven, Gradle, or sbt dependencies, wrappers, plugins, and build logic.

- Review `pom.xml`, Gradle/sbt build files, dependency locks where supported,
  wrappers, repositories, and plugin sources affected by the change.
- Avoid unreviewed SNAPSHOT/dynamic versions and floating plugin references.
  Pin the selected artifacts using the project's supported mechanism.
- Treat build plugins, annotation/compiler processors, `buildSrc`, custom tasks,
  executable settings, and generators as code. Dependency-related build commands
  are not automatically data-only fetching.
- Use supported checksums/signatures and verify wrapper artifacts. Do not add an
  arbitrary repository merely because an artifact is missing.
- Handle Maven settings, Gradle properties, and sbt credential files without
  exposing secret values. Keep private coordinates out of public advisory APIs.
- Run necessary build logic in the approved sandbox; use existing configured
  tests/static checks without introducing a new independent-review gate.
