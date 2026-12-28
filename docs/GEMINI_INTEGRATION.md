# Gemini integration plan

Keep chat intake, coding and model review independent. An issue produced by a Gemini client follows the same authorization checks as any other issue. Direct control from a consumer chat app is not assumed.

| Path | Execution | Scope |
| --- | --- | --- |
| HAPI + Google Antigravity | A local session using the installed agent runtime | Implementation or review after capability checks |
| Gemini API | A dedicated provider adapter, independent of HAPI | Text review of explicitly approved, minimized context |

## Local agent

Consult [HAPI supported agents](https://hapi.run/docs/guide/agents) and [Antigravity model selection](https://antigravity.google/docs/models/). Verify installed versions, available models, authentication and permission mode before use. Probe the supported `hapi agy` path. Do not assume a legacy Gemini CLI wrapper or a particular model entitlement. Resolve models from local configuration and fail explicitly when unavailable.

## API review

Use the [Google Gen AI SDK documentation](https://ai.google.dev/gemini-api/docs/quickstart) when implementing. Disable external review by default. Require a project opt-in, a local credential reference, an approved model, redaction rules, payload limits, timeout and spending cap. Block sensitive content before transmission. No fallback to another provider without policy approval.

Send only permitted diff excerpts and a review rubric. Require structured findings with path, line, severity, explanation and proposed test. Verify paths and lines against the candidate patch and record omitted coverage. The adapter cannot run tests, approve a merge or execute tool calls from the response.

## Contract tests

Simulate missing authentication, unavailable model, quota exhaustion, cancellation, prompt injection in a patch, malformed responses and a changed SHA. Assert no key or raw diff appears in logs. Live smoke tests require explicit opt-in and synthetic data.
