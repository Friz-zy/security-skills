# Python

Use for pip, uv, Poetry, or Pipenv changes. Inspect the relevant `pyproject.toml`,
requirements, lockfile, build backend, and effective package-index settings.

- Prefer the project's locked environment and wheels for the target platform.
  A virtual environment or build isolation is not a security sandbox.
- For pip hash-checking mode, pin and hash all selected direct and transitive
  requirements. Establish hashes from authoritative metadata where available;
  do not silently regenerate an existing trusted expectation.
- Treat sdists, editable installation, `setup.py`, and PEP 517/518 backends as
  executable code. Metadata preparation may run a backend before installation.
  Use the sandbox execution path when this is necessary.
- Keep normal build isolation unless an authorized requirement needs a reviewed
  alternative. Do not confuse dependency isolation with host containment.
- Review additional indexes and private-name resolution to avoid dependency
  confusion. Inspect configuration without printing `.pypirc`/pip credentials.
- Use approved isolated installs; host/system Python changes require the Core's
  explicit approval. Run only the project's relevant existing checks.

Primary reference: [pip secure installs](https://pip.pypa.io/en/stable/topics/secure-installs/).
