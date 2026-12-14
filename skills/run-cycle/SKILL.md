---
name: run-cycle
description: Orchestrator playbook - runs one full build/fix cycle with the agent team (architect → acceptance tests (red) → maker → CI gates → reviewer + breaker → maker fixes, max 3 rounds → verifier → judge → techwriter → healer), logging every step. Use when the owner asks to build a feature or version, or to run the team.
disable-model-invocation: true
argument-hint: "[what to build or fix]"
---

# Run a team cycle

You are the **orchestrator** (the main session). You plan, launch the agents, pass their handoffs along, keep the log, and push to git. You do not do the agents' jobs yourself, except quick smoke checks.

Task for this cycle: $ARGUMENTS

## 0. Prepare
1. Read `docs/project-profile.md`. If it is missing, run `/my-agents:bootstrap-project` first and stop.
2. From the profile's **Roles for this project**, take the roles to use. Skip roles the project turned off.
3. Create a task list with one item per step below.

## 1. Brief and contract (architect)
Launch `my-agents:architect` with the owner's request. It updates `docs/build-brief.md` (a new versioned section, "owner-approved" only after the owner confirms) and `docs/core-api.md`.
Every requirement in scope is a vertical slice with a check (`acceptance-first`). A requirement without a check goes back to the owner, not to the maker.
If the request is ambiguous or expensive to redo, show the owner the brief summary and wait for approval before step 2.

## 1b. Acceptance tests first (red)
Launch `my-agents:functional-tester` (or `my-agents:verifier` when the project has no split testers) with the brief section and `core-api.md`: one acceptance test per user-facing requirement, through the real entry point, mapped in `tests/requirements.json`. Confirm they run **red** for the right reason before the maker starts. The maker does not edit them.

## 2. Build (maker)
Launch `my-agents:maker`. For large work, split it into a backend/core maker and a frontend maker. **Core first or in parallel only when the contract is already written**; the frontend maker builds only against `core-api.md`.
Keep the maker's **Tests needing update** list for step 5.
Then run the CI gates (`ci-gates`) on the branch. Red gates go straight back to the maker; agent review starts only on green.

## 3. Check (in parallel)
- `my-agents:reviewer`: reads and reports (no edits).
- `my-agents:breaker`: attacks with its own ports and scripts.
- Optional: `my-agents:simplifier`, but only after the reviewer and breaker findings are fixed, never in parallel with the maker.

## 4. Fix (maker)
Give the maker all must-fix and should-fix findings (nits when cheap). Repeat steps 3-4 until there are no open must-fix or critical/high findings, or the owner accepts the risk in writing (record it in the profile's accepted-risks list).
**Round limit**: at most 3 fix rounds (the profile can change the number). If findings are still open after the last round, stop and give the owner the open list; do not start a fourth round on your own.

## 5. Verify
Launch `my-agents:verifier` (or the unit / functional / regression testers the profile lists), passing the maker's **Tests needing update** list. Require the full report command from the profile.

## 5b. Judge
Launch `my-agents:judge` with the brief section, the requirement ids in scope and the report paths. Do **not** pass the maker's report. REJECTED goes back to step 4 (it counts as a round); OWNER DECISION goes to the owner. Only an ACCEPTED cycle continues.

## 6. Document
When user-visible behaviour changed, launch `my-agents:techwriter` (user docs, changelog, release notes).

## 7. Learn (healer)
Launch `my-agents:healer` at the end of every cycle. Give it your own lessons as orchestrator (what went wrong in coordination).

## 8. Close
- Fill in the `pending` token and runtime columns in `AGENT_LOG.md` from the **per-run** runtime figures of each agent — one agent's own usage per row, never the session-wide running total (see `agent-log`). Each row also carries the model the run used.
- Smoke check: build plus the fastest test suite. CI must be green on the final commit.
- Append one line for this cycle to `metrics/cycles.jsonl`, in the format of the `quality-metrics` skill, with numbers taken from the reports and the log (never estimated; `null` when unknown). Commit it with the cycle.
- Commit with a message naming the version and the agents run; push only when the owner asked for it or the profile says so.
- Tell the owner: what was built, the judge's verdict, the cycle's rounds and breaker findings, test counts, open findings and accepted risks, the healer's proposed changes, and the "Promote to my-agents" candidates.

## Coordination rules (learned)
- Give each agent everything it needs in its prompt: the task, the files, the previous report path, the ports, and the log path. Agents do not see this conversation.
- Never run two agents that edit the same files at the same time. Readers (reviewer, breaker, testers) can run in parallel with each other.
- After a container restart, check which reports exist on disk before relaunching; reports are written incrementally.
- One working directory only; if a git mirror exists, only the orchestrator syncs it.
