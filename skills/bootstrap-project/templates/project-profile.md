# Project profile: <project name>

Every agent reads this file first. It holds the project's facts and the project-specific rules for agents. The generic rules live in the my-agents plugin; rules here win when they conflict, except for honesty and safety.

## Team
- Developer: `<slug>` (lowercase, no spaces; used as the first half of the `<developer>/<agent-type>` identifier in `AGENT_LOG.md`, e.g. `zskerecsen`)
- Default model for agents: `<claude-opus-4-7 / claude-sonnet-5-5 / ...>` (the model the orchestrator spawns subagents on unless it overrides per-call; recorded in the log's `Model` column)

## Product
- What it is: <one paragraph>
- Users: <who, and in what situation>
- Platforms: <web / iOS / visionOS / Android / CLI ...>
- Languages: UI <hu/en>, user docs <hu/en>, code and reports <en>, agent log <hu/en>

## Stack conventions
- Stack: <for example React + Vite + Firebase (Auth, Firestore, Hosting); or SwiftUI + SwiftData + HealthKit>
- Style additions or overrides to `coding-style`: <for example "no TypeScript", "no CSS framework">
- Shared helpers that must be reused: <for example `dayKey`, `sumNutrients`, `AppColor`, `toCsv`>

## Paths
- Project directory (the only place agents work): `<absolute path>`
- Git mirror (orchestrator only, agents never edit): `<path or none>`
- Source: `<web/src, ZestaraApp/ ...>`
- Pure logic library: `<web/src/lib/ ...>`
- Tests: `<tests/ ...>` (unit `<...>`, functional `<...>`, regression `<...>`, breaker `<...>`)
- Reports: `docs/reports/` · Log: `AGENT_LOG.md`

## Never touch
- <Archive/, GarminWatchApp/, privacy policy files, production config ...>
- Persisted identifiers: <database model names and stored fields, bundle ID, storage/keychain keys, sync ids>

## Commands
| Purpose | Command |
|---|---|
| Install | `<npm ci>` |
| Dev / run | `<npm run dev>` |
| Build | `<npm run build>` |
| All regression tests | `<npm test>` |
| Unit | `<...>` |
| Rules / contract | `<...>` |
| Functional / E2E | `<...>` |
| Load | `<...>` |
| Breaker suite | `<...>` |
| Test report (coverage + requirements) | `<npm run test:report>` |
| Coverage XML for diff coverage | `<coverage/cobertura-coverage.xml>` |
| Mutation test (weekly, report-only) | `<npx stryker run>` |
| Build matrix | `<xcodebuild ... per platform and configuration>` |
| Deploy (owner request only) | `<...>` |

## Ports (one set per agent, so agents can run in parallel)
| Agent | Ports |
|---|---|
| verifier / testers | `<Auth 9099, Firestore 8080, Vite 5173>` |
| breaker | `<Auth 9199, Firestore 8180, Vite 5273, hub 4510, logging 4610, UI off>` |
| simulator name (Apple) | `<"Project Tests">` |

## Roles for this project
On: <architect, maker, reviewer, breaker, verifier, judge, techwriter, healer>
Off: <simplifier, unit-tester, functional-tester, regression-tester>
Notes: <for example "split the maker into core and frontend for large versions">
Fix round limit: <3>
CI gates not applicable: <gate → reason, or none>

## Privacy and data
- Personal or health data stored: <what, where>
- What may leave the device or server, and when: <...>
- Policy files to keep in sync: <PrivacyPolicy.txt, PrivacyInfo.xcprivacy, privacy.html>

## Accepted risks (owner-approved)
| Id | Risk | Mitigation | Approved |
|---|---|---|---|

## Project rules for agents
The healer maintains this section. One rule per line, with its evidence in brackets.

### All agents
- 

### architect
- 

### maker
- 

### reviewer / simplifier
- 

### breaker
- Standing attack classes for this project: 

### verifier / testers
- 

### judge
- 

### techwriter
- Audience: <for example a non-developer host; plain short sentences>
- Deliverables: <README, admin manual, user quick guide, CHANGELOG>
