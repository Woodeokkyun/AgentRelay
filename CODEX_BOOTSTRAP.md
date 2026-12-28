# First development task

Run this task from the checkout containing these documents. Read AGENTS.md, SECURITY.md and docs/ROADMAP.md. Verify the repository and current branch. Preserve changes and create a separate feature branch from the docs commit or its merged successor.

## Build Phase 0 and the read-only portion of Phase 1

1. Inspect the available Node.js LTS and pnpm toolchain. Pin compatible versions. Initialize a minimal strict TypeScript workspace and Vitest. Commit the lockfile. Add ignores for secrets, state, logs, worktrees and build outputs.
2. Implement operator configuration validation, repository identity checks and the deterministic eligibility policy in docs/ARCHITECTURE.md and SECURITY.md. Use synthetic examples only.
3. Add a fixture-backed poller, an injectable read-only GitHub source, a SQLite migration and atomic intake deduplication. Keep a preview entirely side-effect free. Allow fixture ingestion to a temporary test store.
4. Implement a fake adapter for the contract in docs/ADAPTER_SPEC.md. Reject all live dispatch, GitHub writes and provider calls in this milestone. Preserve an explicit blocked reason for unsupported operations.
5. Document working local commands for configuration checking, preview, fixture replay, status, type checking and tests. Update README with actual behavior and limitations. Do not advertise npm installation yet.
6. Run type checks, build, offline tests and duplicate replay across a restart. Include negative tests for unauthorized actors, edited issues and ambiguous receipts. Use docs/TESTING.md to identify later tests.

## Acceptance example

A synthetic issue numbered 7 appears twice in the same enrolled repository. Preview explains eligibility without writing. Fixture replay stores one queued request. Restarting and replaying still shows one request. Changing the issue body after approval blocks execution. An identical issue number in another enrolled project creates a separate record. No live agent is contacted.

Return the branch, commit SHA, changed files, exact commands and results, missing prerequisites and recommended Phase 2 probe. Do not publish, merge, start a daemon at login or touch another repository. Stop before Phase 2.
