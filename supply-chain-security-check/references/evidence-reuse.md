# Evidence Reuse

- Reuse artifact checks by ecosystem/name/version/source/digest/platform and relevant hook configuration. Changed execution authority needs sandbox review.
- Reuse advisory results with their retrieval time and source/coverage. Refresh for new relevant warnings, an expired project freshness policy, or release decisions needing current data. Do not query identical coordinates twice merely because resolution and installation are separate commands.
- Keep caches task- or tenant-scoped, protected from untrusted writes, and free of secret values. Do not reuse another tenant's private graph or results.
- Store only useful metadata in an approved cache; use temporary scratch data otherwise. Unknown historical provenance alone does not demand reconstruction.