# Sensitive Changes and Authorization

Read before materially changing production, data, external commitments, trust instructions,
credentials, CI/deploy/signing authority, or a required security control.

## Decide from the Actual Effect

- Identify the exact operation, target account/tenant/environment, expected effect, and existing authorization.
- Inspect or prepare a reviewable diff/plan first where practical. Do not ask the user to approve an unexplained action.
- Editing a manifest, formatting `AGENTS.md`, inspecting a workflow, or reviewing a reversible local migration is not itself a production or trust change.
- Newly executing untrusted code with secrets, expanding permissions, changing a trust root, deploying to production, or destroying valuable data is a material effect.
- Read-only production access can still expose confidential data: use the already approved scope and current runtime authorization rather than a blanket repeated approval.
- Revise tentative risk based on evidence. Do not treat correcting an erroneous risk label as a policy waiver.

## Approval

- Reuse a clear, current operator request or confirmation that covers the known action, target, scope, and material impact.
- Obtain an informed scoped decision when material effects exceed that authorization, a project/runtime gate requires it, or a mandatory exception is requested.
- Before irreversible or difficult-to-reverse work, prepare practical recovery, backups where needed, or explicitly identify that no recovery exists. Do not claim a rollback was tested without evidence.
- Do not infer publication, message sending, financial transactions, legal commitments, or production application from a request merely to draft or prepare them.
- For a bounded batch, one approval may cover its stated targets and limits. Changed targets, privileges, destinations, amounts, or expired scope require reassessment.
- Once authorized and required controls are satisfied, execute the action. Do not reopen the same approval without a material change.
- Deleting task-created disposable fixtures is ordinary cleanup. Do not treat it like deleting user data or shared resources.

## Independent Review

Use independent review when required by the project/runtime or an established process for the
specific security boundary. Do not add a universal second reviewer for every infrastructure,
credential, cryptography, or migration-related file.

Respect the required reviewer identity and independence. A second agent may assist review but
cannot substitute for a human reviewer or approval required by that policy. If required review is
unavailable, prepare the change and continue unrelated work; do not invent review completion.

## Protected Authority

Review material authority changes in trusted agent instructions, security policy, permission
configuration, CI workflows, sandbox/dependency helpers, and release/signing configuration.
Examples include `AGENTS*`, `SECURITY.md`, `.github/`, other CI files, and policy/runtime configuration.

A path match prompts attention to the diff, not automatic escalation. Generated copies inherit the
review of their source when generation introduces no additional authority change. Never edit a
control simply to make the current task's failed check disappear.

## Exceptions and Failures

- Distinguish approval of a permitted action from an exception to policy.
- Record a real exception's affected rule, reason, exact scope, owner, compensating controls, and expiry in the project's existing mechanism. Do not require a separate form for every routine approval.
- Do not invent or self-approve exceptions, weaken runtime restrictions, or treat user consent as proof that a missing isolation boundary exists.
- Honor non-waivable controls and instruction precedence. If the required boundary cannot be met, use an approved alternative or defer the affected execution.
- Before retrying an external write after a timeout, establish whether it already succeeded or use supported idempotency. Do not duplicate a payment, deployment, message, or migration.
- Report only material findings, missing controls, recovery limitations, and the next viable action. Keep ordinary evidence in existing diffs, logs, locks, and tool results.
