---
name: testing-standards
description: How the team writes, runs and reports tests - test pyramid (unit, rules/contract, functional/E2E, regression, load), determinism, known-issue wrappers instead of weakened assertions, port separation, requirements traceability and the coverage report. Use when writing or running tests or judging test results in any project.
user-invocable: false
---

# Testing standards

## The suites
| Suite | What it covers | Owner |
|---|---|---|
| Unit | Every pure function: normal, boundary (zero, negative, empty, huge), invalid input | unit-tester or verifier |
| Rules / contract | Every allow **and** every deny path of server rules or API authorization; client/server parity blocks (for example name normalization) | verifier |
| Functional / E2E | Real user journeys end to end against emulators or in-memory stores | functional-tester or verifier |
| Regression | One pinned test per fixed bug, named after the bug; build matrix of every supported platform and configuration | regression-tester or verifier |
| Load | Realistic concurrency (for example 80-500 simulated users), reporting p50/p95 latency and errors | verifier |
| Breaker | Attack scripts owned by the breaker | breaker |

`npm test` (or the profile's equivalent) runs all regression-relevant suites with one command.

## Rules
- **Deterministic**: no real network, no real API keys or secrets, no dependence on the current date, time zone or locale unless the test sets them. Use stubs and in-memory stores or emulators.
- **Never weaken an assertion to get a pass.** When a test exposes a real bug, keep the correct assertion, wrap it in the framework's known-issue marker (`withKnownIssue`, `XCTExpectFailure`, `test.fails`, `xfail`...) and report the bug with file and line. The suite stays green and the bug stays visible.
- **Testers do not fix production code.** They report it with the failing test name.
- **Isolation**: each suite owns its folder; shared helpers are prefixed with the suite name so suites cannot collide.
- **Ports**: each agent that runs emulators or servers uses its own ports from the project profile, so verifier and breaker can run in parallel. Never use another agent's ports.
- **Contract changes**: update exactly the tests in the maker's "Tests needing update" list first; any other failure is a regression (see `contract-first`).
- **Re-runs**: re-check every observation from the previous report, or list it as "not re-checked" with the reason.
- **Incremental reports**: write the report file after each suite so a restart does not lose results.
- **Exact numbers**: report passed / failed / skipped / known-issue counts from the real output. Never claim a run you did not perform.
- Browser E2E: use the preinstalled Playwright/Chromium when available; do not run browser installers in CI-like sandboxes; turn traces off unless debugging.

## Traceability and coverage report (standing owner rule)
Every full verification run ends with a test report (the profile names the command, for example `npm run test:report`) that writes `docs/reports/test-report.md` and a JSON twin with:
- **Requirement coverage**: `tests/requirements.json` maps each requirement id from the build brief to test names. A requirement counts as covered only if a mapped test asserts it and actually ran. The report lists references to tests that no longer exist.
- **Code coverage**: per file and per area (unit plus E2E), in percentages.
- **Run results**: pass/fail per suite, in percentages and counts.
Keep `requirements.json` in sync whenever tests are added or renamed.
