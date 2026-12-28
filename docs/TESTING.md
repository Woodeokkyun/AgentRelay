# Verification plan

Use a temporary SQLite database, fake clock, synthetic repositories and deterministic provider fixtures. Keep default tests independent of GitHub access, a local HAPI installation and paid model calls.

| Scenario | Required assertion |
| --- | --- |
| One approved issue delivered twice | One job and at most one dispatch |
| Poll crash between page read and cursor save | Replay loses no requests and creates no duplicate |
| Issue edited after authorization | Block until a fresh authorized action |
| Untrusted labeler, fork PR or fake completion comment | No execution or transition to success |
| Two repositories with issue 7 | Distinct tasks, worktrees and destination reports |
| Lost response after dispatch | Reconcile or block. Never resend on timeout alone |
| Worker returns a different nonce or attempt | Ignore for job completion |
| Host goes offline during review | Preserve pending or blocked state, no substituted reviewer |
| Candidate advances during review | Reject stale review and request a fresh SHA check |
| Report accepted but reply lost | Reconcile author and marker before retry |
| Sensitive path or token in result | No secret leaves the worker boundary |
| Model-only review | No execution claim or invented test pass |

## Live acceptance

Use an explicitly enrolled sandbox repository and a disposable session. Begin with a read-only probe. Record runtime versions, task and attempt, redacted receipt, expected and actual SHA, check results and report URL. Test cancellation and restart before unattended operation. Keep the integration disabled if correlation fails.

For an independent review drill, submit one deliberately failing fixture and one correction. Require the reviewer to identify the failing check, then certify only the corrected SHA. Report skipped checks separately. A green unit suite does not establish end-to-end delivery.
