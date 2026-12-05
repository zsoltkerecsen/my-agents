---
name: ci-gates
description: Deterministic quality gates - what CI runs on every pull request (format, lint, types, unit, contract, build, acceptance/E2E, security scans), branch protection, and the rule that a scripted check always beats an agent's judgement. Use when setting up a project, changing CI, deciding whether a change is mergeable, or turning a lesson into a check.
user-invocable: false
---

# CI gates

Agents can be talked into a pass; a script cannot. Anything a script can decide is decided by CI, not by an agent's reading of the code. Agent review (reviewer, breaker, judge) comes **after** the gates are green.

## The gates, in order (any red gate blocks the merge)
| # | Gate | Typical tools |
|---|---|---|
| 1 | Format | prettier, swift-format, clang-format, black |
| 2 | Lint | eslint, swiftlint, clang-tidy, ruff, actionlint, hadolint |
| 3 | Types | tsc --noEmit, mypy, compiler with warnings as errors |
| 4 | Unit | the profile's unit command, writing Cobertura coverage XML |
| 4b | Diff coverage | `diff-cover`, fails under 80% of changed lines covered (`quality-metrics`) |
| 5 | Rules / contract | allow and deny paths; client generated or checked against the contract |
| 6 | Build | every platform and configuration in the profile's build matrix |
| 7 | Acceptance / E2E | the acceptance tests from `acceptance-first` |
| 8 | Security | dependency audit, secret scan (gitleaks or similar), static analysis where the stack has it, IaC and container scan when present |
| 9 | Report | the profile's test report (requirement and code coverage) uploaded as an artifact |

Gates the stack does not have are listed in the profile as "n/a" with the reason, not silently skipped.

## Rules
- **No weakening to get green**: never disable a gate, add a blanket ignore, lower a coverage threshold or mark a test skipped to pass CI. Known bugs use known-issue markers (`testing-standards`).
- **Pinned versions**: actions by version or commit, base images by digest, dependencies by lock file. No `latest`.
- **Secrets** only from the CI secret store; never echoed in logs.
- **Same commands locally and in CI**: CI calls the profile's commands, so an agent's local run and CI agree.
- **Branch protection** on the default branch: pull request required, all gates required, at least one owner approval, no force push. The owner sets this; agents never change it.
- The orchestrator does not report a cycle as done while CI is red or has not run on the final commit.

## Template
`${CLAUDE_SKILL_DIR}/templates/ci.yml` is a GitHub Actions starting point for a Node project. `bootstrap-project` copies it to `.github/workflows/ci.yml` and replaces the commands with the profile's; for other stacks keep the gate order and swap the tools.

## Turning lessons into gates
When the healer finds a recurring problem, it first asks: can a script catch this? If yes, the fix is a gate (a lint rule, a test, a scanner setting), not a sentence in an agent's instructions (see `heal`).
