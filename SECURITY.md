# Security model

AgentRelay is pre-release. Do not connect an unattended worker to an untrusted repository. Report concerns through private GitHub vulnerability reporting if enabled. Otherwise request a private channel without posting secrets or exploit details.

## Trust boundary

An issue can request work but cannot authorize it. Enroll a repository by immutable ID and owner/name. Validate the author and the actor who applied the ready label against local numeric allowlists. Fetch the label event and current issue from GitHub. If evidence is missing, skip dispatch. Reject pull requests returned by the issues API, forks as input sources, unknown actors and closed issues.

Bind approval to a digest of title and body. Reject any edit after approval until a fresh authorized approval. Recheck scope, digest, label and repository identity immediately before dispatch. Ignore arbitrary comments as commands. Deduplicate across polling pages. The issue cannot set a shell command, filesystem path, session, provider credentials, spending limits or approval policy.

## Execution boundary

- Start in dry-run. Restrict the worker to a disposable worktree under a local allowlisted root. Reject symlink escapes. A worktree alone does not sandbox a process.
- Use a dedicated unprivileged account or equivalent isolation with an explicit environment and network policy. Avoid inherited secrets, SSH agents and unattended permission bypass. Never run untrusted project install hooks on a privileged host.
- Restrict credentials to required repositories and actions. Separate read access from report writes. Use short-lived credentials where available. No provider key in YAML, Git, job payloads, CLI arguments, artifacts or logs.
- Enforce time, size, concurrency and retry limits. Disable public ingress by default. Refuse live execution when required controls cannot be enforced.

## Publishing boundary

Only the reporter writes to the original issue. Validate repository, issue, run and attempt before posting. Build from allowlisted fields, strip mentions and redact paths and secrets. Never include raw prompts, terminal output or private artifacts. Suppress reports when visibility changes until reauthorized. Never run a command suggested by a reply.

## Incident response

Pause intake, disable dispatch, revoke affected credentials and inspect task IDs and audit timestamps. Reconcile uncertain jobs before resuming. Preserve redacted evidence. Record explicit cancellation separately from confirmed worker termination.
