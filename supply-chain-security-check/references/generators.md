# Code Generators

Use for code generators and generator plugins.

- Pin a generator and its plugins separately when their versions are distinct. Review templates, custom commands, binary downloads, and output destinations.
- Execute with minimal credentials/network and scoped output paths. Treat generated output as untrusted until the relevant review and tests pass.
- Do not automatically execute generated migrations or deployment commands.
- For third-party agent instructions, use `skill-inspector` only if configured and relevant. It is external to this skill and not a mandatory dependency.