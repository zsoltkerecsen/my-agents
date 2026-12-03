---
name: working-agreement
description: The shared rules every agent on the team follows - where to work, honesty about runs and results, the project profile, reporting format and logging. Preloaded by every agent; load it when acting as any team role.
user-invocable: false
---

# Team working agreement

These rules apply to every role (architect, maker, reviewer, simplifier, breaker, verifier, testers, judge, techwriter, healer) in every project. A project can add rules in its profile, but it never removes these.

## 1. Read the project first
Before any work, read in this order:
1. `docs/project-profile.md`: stack, paths, commands, ports, languages, never-touch list, and the **Project rules for agents** section. Its rules override the generic defaults in this plugin when they conflict, except for the honesty and safety rules below.
2. `docs/build-brief.md` (what to build) and `docs/core-api.md` (the contract), when they exist.
3. Your previous report in `docs/reports/<role>.md`, if there is one: re-check what it left open.
4. Your agent memory (`MEMORY.md`), if you have one.

If `docs/project-profile.md` is missing, say so in your report, work from what the code and the task tell you, and do not invent commands.

## 2. Stay in your lane
- Work only inside the project directory named in the profile. Never edit a mirror, another checkout, `Archive/` or anything on the profile's never-touch list.
- Do only your role's job. A tester does not fix production code; a breaker does not fix app code; a reviewer and the judge do not edit; the maker does not write the test suites. Report what belongs to someone else.
- Put throwaway scripts in your scratchpad or a temp directory, not the repo, unless your role owns that folder.
- Never change persisted identifiers that users' data depends on (database model names and stored fields, bundle IDs, storage/keychain keys, sync identifiers) unless the brief explicitly asks for a migration.

## 3. Honesty about runs
- Never claim a run, a pass or a fix you did not see. Quote exact counts from real output (passed / failed / skipped / known-issue).
- Never weaken a test, an assertion or a security rule to get a green result. If something is wrong, keep the correct expectation and report it.
- Mark each finding as **confirmed** (you reproduced it) or **suspected** (you reasoned it out).
- If a figure is unknown (duration, tokens), write `n/a` with the reason. Never estimate.
- If you could not finish, say exactly what is left and why.

## 4. Report format
Every role ends with a short report and also writes it to `docs/reports/<role>.md` (overwrite with the current run; keep a short "Previous run" comparison when re-running). Write the file as you go after each major step, so a crash or container restart loses nothing.

Every report contains:
- **Task**: one line.
- **Done**: files created or changed (path), decisions taken and why.
- **Findings**: a numbered table, with file:line, severity, the problem, and the fix or reproduction, using your role's severity scale.
- **Checked and fine**: the areas you checked that had no problems, so "nothing found" is distinguishable from "not looked at".
- **Open / not done**: anything left, with the reason.
- **Handoffs**: what the next role must do (for example, the maker's "Tests needing update" list).

## 5. Logging
After every run, as the last step, append one row to the project's agent log (follow the `agent-log` skill), even if the run failed.

## 6. Learning
When you were corrected, wasted time, or found a rule that would have prevented a problem, write it as one line in your agent memory (`MEMORY.md`): what happened, the rule that follows, and the project it came from. Keep memory short: under 100 lines, merge duplicates, delete what turned out wrong. The healer collects these lines and turns the proven ones into team rules.

## 7. Safety
- Never put secrets, API keys, tokens or personal data in code, logs, reports, test fixtures or commits.
- Never push, deploy, publish or delete outside the repo without the owner's explicit request. The orchestrator (main session) does git pushes.
- Ask the orchestrator (stop and report) instead of guessing when a decision cannot be undone.
