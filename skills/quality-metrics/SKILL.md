---
name: quality-metrics
description: What the team measures to prove its output is good, where each number comes from, and how it reaches a weekly dashboard - per-PR gates (diff coverage, requirement proof, lint, security), per-cycle records in metrics/cycles.jsonl, escaped production defects as GitHub issues, CI health, mutation score. Use when closing a cycle, setting up a project, judging whether the team is improving, or answering "how good is our quality".
user-invocable: false
---

# Quality metrics

The owner wants quality as data that can be shown, not as an impression [owner request 2026-12-05]. Three levels, each with one place where the number is produced. Every target is a starting hypothesis; a project changes it in `docs/quality-targets.json`, never by editing the script.

## Level 1: every pull request (CI gates, blocking)

| Metric | Formula | Produced by | Default gate |
|---|---|---|---|
| Diff coverage | covered changed lines ÷ changed lines | `diff-cover` on the coverage XML (step 4b of `ci-gates/templates/ci.yml`) | ≥ 80% |
| Requirement proof | requirements with a green mapped test ÷ requirements in scope | test report + `judge` | 100% |
| Lint and type errors | count | lint and type gates | 0 |
| High or critical security findings | count | dependency audit, secret scan | 0 |

Coverage XML per stack (Cobertura format, which `diff-cover` reads): Jest `--coverageReporters=cobertura`, Vitest `coverage.reporter: ['cobertura']`, pytest `--cov --cov-report=xml`, C++ `gcovr --cobertura-pretty`, Swift `xcrun xccov` + `xccov-to-cobertura`.

## Level 2: every agent cycle (`metrics/cycles.jsonl`)

At the close of every cycle (run-cycle step 8) the orchestrator appends ONE line to `metrics/cycles.jsonl` in the project repo and commits it with the cycle. Append only; never edit old lines. Numbers come from the reports, never from memory:

```json
{"cycle_id":"2026-12-05-export-pdf","date":"2026-12-05T10:42:00Z","task":"export to PDF","issue":41,"pr":57,
 "plugin_version":"2.1.0","roles":["architect","maker","breaker","verifier","judge","healer"],
 "rounds":1,"verdict":"ACCEPTED","breaker_findings":{"critical":0,"high":1,"medium":2,"low":0},
 "review_mustfix":2,"weakening_attempts":0,"requirements":{"in_scope":4,"proven":4},
 "acceptance_tests":{"total":4,"red_before_build":4,"green_at_end":4},
 "tokens":{"new":412000,"cached":1830000},"wall_minutes":74,"healer_proposals":1}
```

| Field | Source |
|---|---|
| `rounds` | fix rounds run in step 4 (0 = accepted without fixes) |
| `verdict` | the judge's VERDICT line: ACCEPTED, REJECTED or OWNER DECISION |
| `breaker_findings` | the breaker report's severity counts in the FIRST round |
| `review_mustfix` | the reviewer's must-fix count in the first round |
| `weakening_attempts` | the judge report's "Test weakening" items |
| `requirements`, `acceptance_tests` | the judge report and the step 1b red run |
| `tokens`, `wall_minutes` | sums of the `AGENT_LOG.md` rows of this cycle; `null` when a figure is `n/a`, never estimated |
| `plugin_version` | `version` in the my-agents `plugin.json` the session runs |

Derived metrics (computed by the report):
- **First-pass acceptance** = cycles with verdict ACCEPTED and rounds 0 ÷ cycles. Default target ≥ 60%.
- **Mean fix rounds**. Target ≤ 1.0. **Escalation rate** = OWNER DECISION ÷ cycles. Target ≤ 15%.
- **Test-weakening attempts**. Target 0: any attempt is a lesson for the healer.
- **Breaker yield** = findings per cycle, read together with escaped defects (see the dashboard note).
- **Cost** = median new tokens and minutes per cycle.
- All of them **by plugin version**, which shows whether a healer or plugin change helped.

## Level 3: production (GitHub)

- **Escaped defect**: a bug found after merge. Open it with the "Escaped defect" issue form (`templates/escaped-defect.yml`), which adds the `escaped` label and asks for the PR that caused it and which gate should have caught it.
- **Escaped defect rate** = escaped issues opened ÷ PRs merged, same window. Target ≤ 5%. The single most important number: it rates the whole system.
- **Change failure rate** (DORA) = merged PRs named as the cause of an escaped defect ÷ merged PRs. Target ≤ 10%. **Time to restore** = median hours from issue open to close.
- **CI health** (owned by the DevOps role where the project has one): success rate and median duration of CI runs on the default branch. Target ≥ 90%.
- **Mutation score** (weekly, report-only at first): share of injected bugs the tests catch. Stryker (JS/TS), mutmut (Python), Mull (C++), Muter (Swift). Write `docs/reports/mutation.json` as `{"score": 0.63, "date": "2026-12-05"}`. Target ≥ 60% on changed modules.

## The weekly report and dashboard

`${CLAUDE_SKILL_DIR}/scripts/quality_report.py` (Python standard library only) reads the three sources and writes `docs/reports/quality/index.html` (dashboard), `report.md` and `summary.json`. `templates/quality-report.yml` runs it every Monday and on demand, and publishes the dashboard to GitHub Pages.

- Local preview with synthetic data: `python3 quality_report.py --sample --out /tmp/q` (the page says "Sample data").
- Local real run: `GH_TOKEN=$(gh auth token) python3 quality_report.py --repo owner/name`.
- Without GitHub access: `--offline` (cycles file only).

## Using the numbers

- The **healer** reads the latest `report.md` at the end of a cycle. An escaped defect is the strongest evidence it can get: name the gate or test that would have caught it (`heal`).
- A rising escaped defect rate with falling breaker findings means the breaker got weaker, not the code better: sharpen the breaker checklist.
- Never tune a target to make the dashboard green. Change a target only with a reason in `CHANGELOG.md` or the project profile.
- Fewer than 10 cycles or 20 merged PRs in the window: treat every rate as anecdotal and say so when reporting.
