# AgentRelay

AgentRelay is a proposed self-hosted coordinator for coding agents. Its first workflow takes an authorized GitHub issue, delegates it to a local HAPI session, and returns a reviewable result to the same repository.

**Status** — Design stage. No runnable release or published package yet.

## Example workflow

1. A maintainer requests a change in an opted-in repository.
2. A local worker verifies the request, records it, and routes it to a project-specific session.
3. An independent reviewer checks the exact commit and reports test results.
4. The maintainer reviews the outcome and decides whether to merge.

The first target is HAPI with Codex. Google Antigravity and a separate Gemini API review adapter are planned. The core will keep project routing, job history, and provider credentials separate.

## Contributing

Use synthetic examples in public discussions. Never post API keys, private repository contents, machine identifiers, or raw agent logs. No license has been selected yet.
