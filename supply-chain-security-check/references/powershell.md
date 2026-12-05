# PowerShell

Use for PowerShell Gallery modules, manifests, scripts, and dynamic execution.

- Pin and review the exact module publisher/source/version before installation.
  Review `.psd1`, `.psm1`, `.ps1`, module initialization, and binary components
  involved in the operation without loading unreviewed code merely to inspect it.
- Follow Core's exact-reviewed-copy procedure for downloaded scripts.
  Treat `Invoke-Expression`, dynamic script blocks, and download-and-execute
  combinations as execution risks requiring inspection and appropriate isolation.
- Check credential access, registry/filesystem changes, remoting, persistence,
  and secondary downloads relevant to the script's actual behavior.
- Do not weaken execution/security policy to bypass a restriction. Execution
  policy is not a substitute for an approved sandbox.
- Prefer isolated module installation; host/user-wide installs require approval.
- Use existing ScriptAnalyzer or configured checks where useful, without
  automatically installing new host tools solely to complete this review.
