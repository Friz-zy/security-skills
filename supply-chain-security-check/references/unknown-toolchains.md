# Unknown Toolchains

Use when a dependency/build tool's execution behavior is not yet understood.

1. Identify its manifest, resolved-version state, sources, integrity checks,
   install/build hooks, plugins, automatic toolchain downloads, and credentials.
2. Read targeted official documentation or configuration without exposing
   secret values. An unfamiliar tool's existence is not itself a blocker.
3. Prefer native locked or pinned resolution and data-only fetching when
   supported. If resolving metadata executes code, use the sandbox execution
   path; do not demand a fetch-only mode the tool cannot provide.
4. Apply this skill's delta, age, advisory, and artifact checks using supported
   ecosystem mechanisms. State unavailable coverage rather than inventing it.
5. Run required code in an approved sandbox. Apply the parent skill's stopping
   criteria and Core's rule for missing material required checks; continue
   unrelated work.

Record the small set of useful facts for reuse. Do not create a new security
architecture or audit the entire operating system to learn one package manager.
