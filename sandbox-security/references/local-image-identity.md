# Local Image Identity

Use this procedure for an already present image in a bounded, authorized
local test. New image acquisition, production/release use, and concrete
tampering evidence retain their applicable dependency and deployment checks.

## Select Once, Launch the Selected Bytes

1. Identify the local candidate from trusted task/runtime context.
2. Inspect only relevant fields: local image ID, available repository
   digests, workload user, entrypoint, and required version metadata.
   Do not dump image environment values that may contain secrets.
3. Verify an explicitly required source or digest using comparable
   metadata. Unknown is not a match.
4. Resolve a mutable local tag to its immutable local image ID and use
   that ID for the run with `--pull=never`. Do not re-resolve or pull after review.
5. Reuse the approved mounts/privileges/network boundary for that workload.

## Targeted Read-Only Inspection

Use one exact, already-present reference on the approved runtime. These
queries return the local image ID, not the registry manifest digest. If the
reference is missing, stop; do not pull it as part of inspection.

```sh
podman image inspect --format '{{.Id}}' "$SANDBOX_IMAGE_REF"
docker image inspect --format '{{.Id}}' "$SANDBOX_IMAGE_REF"
```

Copy the inspected local ID into `SANDBOX_IMAGE_ID`. This identifies the
candidate only; it does not verify its provenance or runtime isolation.

## Evidence Limits

- A local configuration/image ID and a registry manifest/index digest
  are different identifiers. Compare an expected digest with the same
  type and platform scope; never substitute one for the other.
- A local tag, calculated digest, or configured image label does not prove
  publisher identity or historical supply-chain review.
- Missing optional signatures, OCI archives, layer history, SBOM, or
  registry access alone does not block the scoped local test. Record
  provenance as unknown and treat the image as untrusted execution.
- Do not request registry credentials or pull a replacement merely to
  obtain optional provenance for that test.
- Stop the affected run if a task-required identity cannot be verified,
  a digest mismatches, or there is a concrete tampering/isolation problem.
  Choose another already approved candidate or explain the missing fact.
- User approval to test this image does not approve host secrets/sockets,
  production use, privileged execution, or broader network access.

## Sources

- [Podman image inspect](https://docs.podman.io/en/stable/markdown/podman-image-inspect.1.html)
- [Docker image inspect](https://docs.docker.com/reference/cli/docker/image/inspect/)
