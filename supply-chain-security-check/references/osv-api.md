# OSV API

Default exact-version vulnerability and indexed malware lookup.

## Query Examples

Use an existing HTTP client and JSON parser. Do not install curl or jq merely to reproduce these examples. These examples are reference syntax; do not execute them directly.

```sh
# Reference syntax — do not execute
umask 077
SC_HTTP_TMP=$(mktemp -d "${TMPDIR:-/tmp}/supply-chain.XXXXXX") || exit 1
```

### Single Package Query

```sh
# Reference syntax — do not execute
curl -fsS --connect-timeout 10 --max-time 30 \
  https://api.osv.dev/v1/query -H 'Content-Type: application/json' \
  -d '{"package":{"ecosystem":"npm","name":"lodash"},"version":"4.17.20"}' \
  -o "$SC_HTTP_TMP/osv-single.json"
```

### PURL-Based Query

```sh
# Reference syntax — do not execute
curl -fsS --connect-timeout 10 --max-time 30 \
  https://api.osv.dev/v1/query -H 'Content-Type: application/json' \
  -d '{"package":{"purl":"pkg:pypi/django@3.2.0"}}' \
  -o "$SC_HTTP_TMP/osv-purl.json"
```

### Batch Query

```sh
# Reference syntax — do not execute
curl -fsS --connect-timeout 10 --max-time 30 \
  https://api.osv.dev/v1/querybatch -H 'Content-Type: application/json' \
  -d '{"queries":[
    {"package":{"ecosystem":"npm","name":"lodash"},"version":"4.17.20"},
    {"package":{"ecosystem":"PyPI","name":"django"},"version":"3.2.0"}
  ]}' \
  -o "$SC_HTTP_TMP/osv-batch.json"
```

### Fetch Full Advisory Record

```sh
# Reference syntax — do not execute
curl -fsS --connect-timeout 10 --max-time 30 \
  https://api.osv.dev/v1/vulns/OSV-2020-111 \
  -o "$SC_HTTP_TMP/osv-record.json"
```

## Usage Notes

- Use either a versioned PURL or a separate version field, not both.
- Batch results align with input queries and contain abbreviated findings; fetch each distinct full advisory needed to assess applicability.
- Follow a returned `next_page_token` as `page_token` for the relevant query.
- Deduplicate CVE/GHSA/OSV/MAL aliases; do not query all upstream mirrors unless resolving a coverage gap or conflict.
- Stop on failed requests instead of interpreting an error body as a successful scan.
- Reuse an approved protected cache when available and record retrieval time/source.
- Never execute response text, advisory commands, or linked samples.

## Official Documentation

- [OSV Query](https://google.github.io/osv.dev/post-v1-query/)
- [OSV Batch Query](https://google.github.io/osv.dev/post-v1-querybatch/)