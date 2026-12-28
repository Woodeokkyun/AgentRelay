# Task lifecycle

Use (repository ID, issue number, approved label event ID) as the intake identity. Store a content digest, base SHA and project ID in the snapshot. Replaying a page cannot create another task. Require a fresh authorized ready-label event for a new run and block concurrent runs for the same issue.

| State | Durable evidence | Next step |
| --- | --- | --- |
| queued | Authorized snapshot | Claim in one SQLite transaction |
| leased | Owner, lease expiry and attempt | Revalidate issue, workspace and policy |
| dispatching | Unique operation key recorded before I/O | Send once and persist receipt |
| running | Matched receipt | Poll or reconcile |
| verifying | Validated response envelope | Check allowed branch, SHA, scope and test evidence |
| reviewing | Optional independent review of that SHA | Accept, request bounded revision or block |
| reporting | Sanitized payload in an outbox | Find existing report before creating a new one |
| completed | Confirmed report ID | Keep immutable audit summary |

Rejected requests never enter the executable queue. Failed, cancelled, timed-out and blocked jobs keep their actual outcome even after reporting. A missing or ambiguous receipt enters reconciliation. Never silently return a dispatching or running job to queued. Lease expiry alone cannot establish that a remote process stopped.

## Recovery rules

- Before sending, persist the operation key derived from task ID and attempt. On restart reconcile uncertain sends by matching the prior external invocation. If that is impossible, require operator review.
- For report retries, use a stable marker such as `<!-- agentrelay:task-123:final -->`. Match the expected bot identity as well as marker and issue. After an ambiguous write, confirm remote state before another attempt.
- Recheck cancellation before sending, publishing or retrying. Keep late replies for diagnosis and prevent them from changing terminal state.
- When review is enabled, record the reviewer identity and exact SHA. Return findings to the implementer for at most three revisions. Require a fresh review after every change. Never automatically merge.
- Bound retries for transient reads. Keep transport retries separate from code revision count. Pause for rate limits and record the next eligible time.
