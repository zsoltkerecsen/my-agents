# Healer report: cycle 1 (v1.0 MVP)

Sources: `agents_log.md`, `docs/reports/{review-backend,review-frontend,breaker,verifier}.md`, the orchestrator's lessons and `.claude/agents/*.md`. No security or testing requirement was weakened; all changes add rules or checklists.

## Problems seen

| # | Problem | Evidence |
|---|---|---|
| 1 | Contract drift between parallel backend and frontend work; `core-api.md` out of date, UI adapted twice | orchestrator; review-backend #7 ("neither brief nor core-api says") |
| 2 | Non-ASCII upper-case name (`Szabó Éva`) broke key matching, found late by smoke test | log 18:15; review-backend #3 |
| 3 | Predictable classes found only by Reviewer/Breaker: `read` = `list` on events, PIN/name squatting, homoglyphs, unvalidated fields, unbounded batches, flooding, PIN enumeration, read-quota exhaustion | review-backend #1-#5, breaker run 1 #1-#7 |
| 4 | Intentional contract changes broke tests (e2e 2/43); the Specialist's "tests needing update" list helped | verifier report, log 19:08 |
| 5 | Emulator port conflicts avoided only by ad-hoc assignment | breaker report "How to run", verifier "How to run" |
| 6 | Logger columns assume a cached-token figure that the runtime never reports | log: every row "n/a" in Cache-elt tokenek |
| 7 | Verifier run lost its runtime after a container restart; one observation (wine form race) not re-checked | log 18:55, verifier "Observations" |
| 8 | Two directories (project vs git mirror) risk edits in the wrong place | orchestrator |
| 9 | Verifier definition demanded `@firebase/rules-unit-testing`, but the working suite uses the emulator REST API | verifier report "Dependencies" |

## Changes

- **specialist.md**: rule 7 (edit only `/home/user/cellar-vote`); rule 8 "contract first" (`core-api.md` is the single source, updated before rules/lib/UI; frontend does not invent writes) (1, 8); a security checklist covering list vs get, squatting, Unicode/name parity incl. `Szabó Éva`, field limits, batch bounds (450 chunks), flooding/quota, enumeration, XSS/CSV (2, 3); the final report must list contract changes and a mandatory "Tests needing update" list (4).
- **reviewer.md**: check code against `core-api.md`; an explicit checklist of the same classes plus misleading error handling, and the report says which were checked (1, 2, 3); work only in the project, scratch scripts in the scratchpad, mark reproduced findings "confirmed" (8).
- **verifier.md**: rules tests may use `@firebase/rules-unit-testing` or the emulator REST API (9); a mandatory name-parity block (2); standing ports 9099/8080/5173 and a ban on the Breaker's ports (5); update exactly the tests the Specialist listed, any other break is a regression (4); re-check or list earlier observations (7); write the report incrementally (7); project-only (8).
- **breaker.md**: standing ports 9199/8180/5273/4510/4610 (5); standing attack classes (3); re-runs re-check open findings with a comparison table; project-only (8).
- **logger.md**: the runtime reports one total token figure per run and no cached figure; write `<n> (összes)` and `n/a` for cache; `n/a` with a reason when the figure is lost (6, 7).
- **techwriter.md**: check docs against `core-api.md` as well; project-only (8).
- **healer.md**: project-only; every new rule must cite its evidence.

## Not changed
- No test or security requirement was removed or relaxed.
- The 80-guest minimum for the load test stays as it is. The Verifier already runs 100/200 SDK guests and 500 REST guests.
