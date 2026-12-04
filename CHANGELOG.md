# Changelog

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
