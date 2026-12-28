# Product brief

A maintainer managing several repositories wants to request work from a chat client and review the outcome without supervising terminal sessions. AgentRelay will connect a GitHub issue to an existing local agent setup. A client that can create an issue can serve as an entry point. ChatGPT is one possible client.

## First workflow

1. A maintainer creates an issue in an enrolled repository and marks it with the configured label, initially `relay:ready`.
2. One local process validates identity and scope, snapshots the request and records a durable job.
3. A dedicated HAPI session receives a bounded task. The operator can follow progress by issue number.
4. The worker returns a result with a commit or an explicit reason no code changed. AgentRelay publishes a short, sanitized report to the source issue after checking the evidence.
5. Later, a separate runner reviews the exact candidate SHA and supplies evidence for a draft PR. Merge stays with the maintainer.

## Scope

Use existing runners, credentials and private network paths. No mobile client, terminal streaming, public tunnel, hosted scheduler or general-purpose shell API is required. A GitHub report should remain usable even when chat notifications are unavailable.

## Adoption test

Given two opted-in projects, a restart during execution must never dispatch the same task twice or send a result to the other project. A maintainer should be able to answer who requested the change, what ran, which SHA was tested and what remains unverified from the job record alone.

## Build or reuse

For hosted triggers and mobile agent control, evaluate existing tools such as [Orca Bots](https://orca.dev/docs/bots) and [Orca mobile](https://orca.dev/docs/mobile). Build this project when the operator wants to keep HAPI and apply a consistent repository and review policy across existing sessions. Revisit scope after one real round trip.
