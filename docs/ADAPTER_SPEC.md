# Adapter contracts

Separate the transport that reaches a session from the model that answers. GitHub is an intake and reporting service. An HAPI connection is a transport. A Gemini review request is a provider call. Only adapters declaring workspace execution may receive implementation tasks.

```ts
type Ref = { taskId: string, attempt: number, projectId: string }

type Job = Ref & {
  baseSha: string
  role: "implement" | "review" | "probe"
  candidateSha?: string
  instructions: string
  deadlineUtc: string
}

type Receipt = Ref & { externalId: string }

type Result = Ref & {
  externalId: string
  outcome: "candidate" | "no-change" | "blocked" | "failed"
  commitSha?: string
  summary: string
  checks: Array<{ name: string, outcome: "pass" | "fail" | "skipped" }>
}

interface AgentAdapter {
  capabilities(): Promise<ReadonlySet<"probe" | "implement" | "review" | "cancel">>
  dispatch(job: Job, idempotencyKey: string): Promise<Receipt>
  poll(receipt: Receipt): Promise<Result | "pending" | "unknown">
  cancel?(receipt: Receipt): Promise<"requested" | "unsupported">
}
```

Validate all wire values at runtime. Require candidateSha for reviews. The scheduler chooses the adapter and resolves a session locally. An external ID represents one invocation, never an entire project. If a provider lacks a stable message ID, retain a private correlation nonce with the local receipt and verify it in the response. Treat mismatches as unresolved.

A receipt confirms acceptance only. A result provides claims, not proof. Verify the commit in the enrolled repository and capture test evidence independently. A model-only review cannot claim tests ran. Classify failures as rejected, unsupported, temporarily unavailable, ambiguous delivery, timeout or invalid result. Retry only when delivery is known not to have occurred or provider idempotency is proven.
