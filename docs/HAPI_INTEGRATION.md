# HAPI integration spike

HAPI supplies sessions and peer messaging. AgentRelay owns issue authorization, task correlation and verified reporting. Keep the hub on its existing private network. No inbound webhook server is needed for polling.

## Two distinct hops

1. **Daemon to coordinator.** Check the installed [HAPI CLI](https://hapi.run/docs/guide/cli-reference) and its authenticated session listing. In an isolated trial, test external delivery with an explicit configured peer ID and a message file. Pass arguments as an array without a shell. Only use a dedicated coordinator for the enrolled project.
2. **Coordinator to worker.** Inside a HAPI session use [peer tools](https://hapi.run/docs/guide/peer-sessions) in the same hub and namespace. Use list_peers to verify the expected machine and workspace. Use ping_peer with replyVia set to hub to collect a worker reply. Never select the first idle session by default.

A hub receipt is delivered to the calling HAPI session. A standalone daemon has no implicit calling session. Do not fabricate HAPI_SESSION_ID or expect a peer receipt to appear on the daemon's stdout.

## Prove the return path before enabling writes

- Send a harmless probe with a random nonce, task ID and attempt. Require the coordinator to emit a bounded structured response containing all three. No real code, keys or repository data in the probe.
- Validate the available authenticated read path for the installed version, such as inspect-peer for a dedicated coordinator. Check sender, message ordering and correlation. Never parse an arbitrary latest reply as a successful result. Do not store full transcripts.
- If the read path cannot identify the exact response, stop live dispatch. Evaluate a session-side helper with a local authenticated result channel. An uncertain result must become blocked, not trigger a blind resend.
- Repeat with a delayed peer, unrelated message, daemon restart and offline reviewer. Check that a reply after cancellation cannot revive a job.

## Multi-machine handoff

Assign implementation and review to different registered machines when required by policy. HAPI does not synchronize Git files. The developer publishes a permitted feature ref through a separately authorized workflow. The reviewer fetches that exact SHA into a clean isolated checkout, verifies HEAD, runs checks and returns the tested SHA. Missing credentials or runner tools produce an explicit blocked result. Never fall back silently to reviewing an unrelated local branch.
