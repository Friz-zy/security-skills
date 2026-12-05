# Release Age Verification

- Use the first publication timestamp for the exact application-registry version. Compare UTC timestamps against the Core's 24-hour delay.
- Registry mirrors, tag/commit dates, Go pseudo-version timestamps, advisory discovery dates, and metadata modification times are not substitutes.
- Unknown, inconsistent, or future dates remain unknown. Try the registry's authoritative metadata, then choose a verifiably old suitable release or obtain a scoped exception before proceeding without the required age check.
- Do not reinterpret a supported critical security fix as a reason to skip publisher, artifact, or vulnerability checks.