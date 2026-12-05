# deps.dev API

Optional public metadata and dependency exploration. It is not a second mandatory vulnerability scan. Use an existing HTTP client; these curl examples are read-only reference syntax; do not execute them directly:

```sh
# Reference syntax — do not execute
curl -fsS --connect-timeout 10 --max-time 30 \
  'https://api.deps.dev/v3/systems/npm/packages/react/versions/18.2.0'

curl -fsS --connect-timeout 10 --max-time 30 \
  'https://api.deps.dev/v3/systems/npm/packages/react/versions/18.2.0:dependencies'

curl -fsS --connect-timeout 10 --max-time 30 \
  'https://api.deps.dev/v3/systems/npm/packages/%40babel%2Fcore'
```

- Percent-encode names in URLs.
- Use the actual project resolution, not this generic graph, for platform-specific installation checks.
- Verify consequential source links against upstream; package metadata can contain unverified links.
- Do not send private identifiers to this service.

## Source

- [deps.dev API v3](https://docs.deps.dev/api/v3/)