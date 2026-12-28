# Architecture

One local daemon polls GitHub over outbound HTTPS. SQLite stores job state on the daemon host. HAPI handles agent communication. A second computer can run the reviewer without sharing a database or a writable checkout.

```mermaid
flowchart LR
  I[GitHub issue] --> P[Poller]
  P --> A[Policy]
  A --> Q[(SQLite)]
  Q --> W[Worker]
  W --> H[HAPI adapter]
  H --> C[Local agent]
  C --> H
  H --> V[Verifier]
  V --> Q
  Q --> R[Reporter]
  R --> I
```

## Proposed workspace

| Path | Responsibility |
| --- | --- |
| apps/cli | Validate config, preview intake, inspect and cancel jobs |
| apps/daemon | Poll, lease work, reconcile receipts, flush reports |
| packages/core | State machine, types, policy and adapter interfaces |
| packages/config | Strict YAML schema, local secret references and path validation |
| packages/database | SQLite migrations, atomic claims and report outbox |
| packages/github | Octokit issue reads and scoped report writes |
| packages/orchestrator | Dispatch, verification and later review scheduling |
| packages/adapters/hapi | HAPI transport and compatibility checks |

Target a supported Node.js LTS, pnpm workspaces, strict TypeScript and Vitest. Pin the actual runtime and package manager in the first implementation. Add packages as needed. Core must not import provider SDKs.

## Example operator configuration

Illustrative only. Replace sample identifiers. Read this file from a user-owned configuration directory outside all worktrees.

```yaml
version: 1
mode: dry-run
projects:
  - id: sample
    repository: example-owner/example-project
    repositoryId: "123456"
    baseBranch: main
    workspace: /srv/relay/sample
    allowedActorIds: ["98765"]
    readyLabel: "relay:ready"
    adapter: hapi
    sessionRef: SAMPLE_SESSION_ID
    maxConcurrent: 1
    timeoutSeconds: 1800
```

Treat sessionRef as an environment variable name. Keep the GitHub credential with the reporter and poller. The agent never receives it. Reject unknown keys, duplicate identities, ambiguous workspace mappings and invalid limits. Resolve real paths and verify the configured remote and repository ID before any write. Bind each task to a specific project and base SHA. Do not infer a target from issue text.

## Failure isolation

Use one daemon and one active writer per project initially. Apply bounded backoff for GitHub limits, continue serving unaffected projects, and expose a local health summary. GitHub cursors advance only after locally recording the page. Poll with overlap and deduplicate in the database. Never hold database locks during network calls.
