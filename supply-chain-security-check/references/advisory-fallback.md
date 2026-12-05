# Advisory Fallback and Reuse

## Fallback Strategy

- Reuse identical queries and cached datasets with recorded retrieval time. Refresh when new relevant evidence or the current decision requires it.
- Bound retries; respect backoff/rate limits. Try a relevant upstream source or suitable cached data, then report missing coverage without endless searches.
- Do not label an HTTP error, unsupported ecosystem, stale-only result, or partial response `no known match`. Use `incomplete` for those gaps.
- Continue when other required checks pass and no concrete material finding remains. Do not convert an optional API outage into a new approval gate.
- Retain useful sanitized results in the approved task cache if needed; remove only the temporary directory created for the scan when finished with it.

## Source Selection

Use the smallest relevant set. No account or MCP is required for these public examples. Query only public coordinates. Do not send private package names, manifests, graphs, internal URLs, or credentials.

| Source | Use |
| --- | --- |
| [OSV](https://google.github.io/osv.dev/api/) | Default exact-version vulnerability and indexed malware lookup |
| [Datadog dataset](https://github.com/DataDog/malicious-software-packages-dataset) | Extra npm/PyPI malware manifest check |
| Official ecosystem/upstream advisory | Missing, stale, unavailable, or disputed primary coverage |
| [CISA KEV](https://github.com/cisagov/kev-data), [FIRST EPSS](https://api.first.org/epss/) | Prioritize applicable CVEs when exposure/remediation choices need it |
| [CIRCL](https://vulnerability.circl.lu/documentation/) | Clarify an unresolved advisory; avoid duplicate scans |
| [OpenSSF Scorecard](https://github.com/ossf/scorecard) | Optional investigation of an unfamiliar upstream's practices |

## Notes

- Do not treat Scorecard totals as trust decisions or a missing advisory as safety.
- Read-only examples use known old versions to demonstrate queries, not to recommend their installation.
- Use distro advisories for distro builds and backports.