# Delivery plan

All milestones start unchecked. This repository contains a design, not a deployed relay.

| Phase | Deliverable | Exit evidence |
| --- | --- | --- |
| 0 | Local skeleton, typed policy, fixture intake and fake adapter | Fresh checkout passes offline fixtures and rejects unknown projects |
| 1 | Read-only GitHub polling and SQLite queue | Authorized test issue recorded once across restart, no dispatch in dry-run |
| 2 | HAPI transport | One approved, harmless task reaches a dedicated session and a correlated response returns |
| 3 | Result verification and reporting | One sanitized issue report survives a crash and retry with no duplicate post |
| 4 | Multiple projects | Same issue number in two repositories produces isolated jobs, paths and reports |
| 5 | Independent review | Reviewer checks the submitted SHA. Stale review cannot approve a newer commit |
| 6 | More providers | Gemini review and Antigravity support pass independent contracts. Direct Codex and Claude integrations remain optional |
| 7 | Chat integrations | Verify an authorized client can submit a request and receive a supported notification. Document account limitations |
| 8 | Hardening | Recovery drill, malicious-input suite, resource limits, dependency and license review |
| 9 | Release | Select license and package name, document upgrades, test clean installs and obtain release approval |

## Milestone boundaries

The first useful round trip ends at Phase 3. It requires no automated merge, remote shell endpoint or subscription to another AI provider. Include project identity, authorization and adapter capability checks from Phase 0. Later milestones broaden coverage.

Pause expansion if receipts cannot be correlated or a private report can cross repositories. Investigate before adding more providers. No milestone requires installing software on all available computers.
