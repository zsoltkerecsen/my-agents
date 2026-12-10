# Changelog

## 2.1.0 – 2026-12-05
New skill (minor): quality metrics, so quality can be shown as data.

Evidence: the owner asked for concrete, showable measurements of output quality, at code, process and production level [owner request 2026-12-05]; until now the team logged runs in `AGENT_LOG.md` but nothing turned them into rates or trends, and no record linked a production bug to the PR and cycle that caused it.

- New skill `quality-metrics`: metric definitions with formulas, sources and default targets (escaped defect rate, change failure rate, time to restore, first-pass acceptance, mean fix rounds, escalation rate, test-weakening attempts, requirement proof, breaker yield, cost per cycle, CI health, diff coverage, mutation score), all broken down by plugin version.
- `scripts/quality_report.py` (standard library only) builds `index.html`, `report.md` and `summary.json` from `metrics/cycles.jsonl`, the GitHub API and an optional mutation score; `--sample` previews it with clearly marked synthetic data.
- Templates: `quality-report.yml` (weekly workflow publishing the dashboard to GitHub Pages), `escaped-defect.yml` (issue form with the `escaped` label, the causing PR and the gate that missed it), `quality-targets.json`.
- `ci-gates`: unit tests write Cobertura coverage, and a new diff-coverage gate (4b) fails under 80% of changed lines.
- `run-cycle`: step 8 appends the cycle's record to `metrics/cycles.jsonl` from the reports, never estimated.
- `bootstrap-project`: creates the metrics file, targets, workflow, issue form and label. Profile template: coverage XML and mutation commands.
- `heal`: reads the quality report and every escaped defect as evidence.

## 2.0.0 – 2026-12-03
Workflow change (major): acceptance tests come first, CI gates run before agent review, fix rounds are capped, and an independent judge gives the final verdict.

Evidence: the owner reported that in earlier projects the agents built the UI and the backend but did not wire them together, and nothing caught it before the owner did [owner report 2026-12-03]; the winetasting cycle-1 contract drift that led to `contract-first` (`sources/winetasting/healer-report-cycle1.md`); the verifier both wrote the tests and reported the result, and read the maker's report, so no step judged the work independently of who built and tested it.

- New skill `acceptance-first`: requirements are vertical slices with a Given/When/Then and a named check; one end-to-end acceptance test per user-facing requirement is written from the contract **before** the maker builds and must start red; a slice is done only when it is green. The maker never edits acceptance tests.
- New skill `ci-gates` with `templates/ci.yml` (GitHub Actions): format → lint → types → unit → contract → build → E2E → security → report; no weakening to get green; pinned versions; branch protection set by the owner.
- New agent `judge`: read-only, does not see the maker's report, runs or reads the gates itself, and returns ACCEPTED / REJECTED / OWNER DECISION per requirement with evidence.
- `run-cycle`: new step 1b (red acceptance tests), CI gates before review, a limit of 3 fix rounds (profile can change it), new step 5b (judge); a cycle is not closed while CI is red on the final commit.
- `heal`: fixes are chosen strongest first (CI gate → pinned test → checklist item → role rule); rules are merged and condensed, not only added; rules must be concrete and checkable.
- `architect`: every requirement carries its check. `maker`: reports acceptance tests per requirement and treats unwired layers as not done. `functional-tester` / `verifier`: write the acceptance tests first; the verifier proves, the judge decides.
- `review-checklist`: wiring is checked in both directions (UI → backend and contract → caller).
- `coding-style/references/`: `cpp.md`, `data-migrations.md`, `infra.md`, so specialised stacks stay in one maker instead of separate maker agents.
- `bootstrap-project` and the profile template: `judge` in the default role sets, CI workflow from the template, fix round limit and "CI gates not applicable" fields.

## 1.0.1 – 2026-12-02
Imported the homefinancial project's agent team as evidence and seeded the lessons inbox.
- Added `sources/homefinancial/` with the seven agent definitions (breaker, healer, logger, maker, reviewer, techwriter, verifier) that the homefinancial repo had been maintaining in parallel.
- Appended 13 lessons to `lessons/inbox.md` from homefinancial PRs #67/#68/#69/#70 (drift-killer, own-account transfers, tx kind filter, transfer-pair rules). Each carries its evidence (PR/finding ID) so `promote-lessons` can decide the right skill later.
- The homefinancial `logger.md` is obsoleted by the existing `agent-log` skill (which `promote-lessons` already folded in at 1.0.0); not re-imported as an agent.

## 1.0.0 – 2026-12-02
First version, distilled from two projects' agent teams:
- **winetasting** (`sources/winetasting/`): specialist, reviewer, breaker, verifier, techwriter, logger, healer, and the cycle-1 healer report.
- **myfuelhandling-mobile / Zestara** (`sources/myfuelhandling-mobile/`): breaker, reviewer (cleanup), unit, functional and regression testers.

What changed in the distillation:
- Project facts (paths, commands, ports, product rules) moved out of the agents into a per-project `docs/project-profile.md` (template in `bootstrap-project`).
- Shared rules became skills: `working-agreement`, `coding-style`, `contract-first`, `security-checklist` (with Firebase and Apple references), `testing-standards`, `review-checklist`, `agent-log`.
- New roles: `architect` (the brief and contract work the orchestrator did by hand) and `simplifier` (Zestara's editing reviewer, separated from the read-only `reviewer`).
- `specialist` renamed `maker`. `logger` became the `agent-log` skill.
- Orchestration became the `run-cycle` skill; project setup became `bootstrap-project`; the healer's method became `heal`, plus `promote-lessons` for this repo.
- Every agent has `memory: user` so lessons carry across projects.
