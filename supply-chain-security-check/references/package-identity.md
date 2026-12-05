# Package Identity and Integrity

Use for a new selection, changed artifact/source, release-age decision, or a concrete integrity question. Existing native lock/checksum data is the record; do not create a second manual package inventory.

## Identify the Selected Bytes

- Record ecosystem, canonical name, exact version or full immutable revision, source, platform, and selected artifact in supported lock/checksum state.
- Check the expected upstream/publisher and relevant license policy. A new package does not require an investigation of every maintainer's identity.
- Use authenticated registry metadata and native integrity verification. Preserve expected digests; a changed digest/source/hook needs a new review.
- A first-fetch digest records received bytes but cannot independently prove their publisher or detect a compromised first fetch. State that limitation explicitly in the review record.
- **Authoritative digest comparison**: Compare an expected registry artifact digest (or signed attestation) with the same type and platform scope. Never substitute a local configuration ID, a calculated intermediate digest, or a mutable tag for the authoritative registry artifact digest.
- **First-fetch recording**: Record the exact digest received on first fetch with timestamp and source. Treat it as evidence of what was received, not proof of publisher identity. Do not silently replace an expected digest with a received digest.
- Use signatures, checksum transparency, or signer-bound provenance when supported or required. Do not require optional attestations universally.
- Pin the resolved installation graph; do not replace a library's legitimate compatibility ranges with exact versions merely to make its manifest a lock.
- A Git commit pins source; it does not authenticate a separate release binary.