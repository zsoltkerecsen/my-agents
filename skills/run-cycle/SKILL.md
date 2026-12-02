---
name: run-cycle
description: Orchestrator playbook - runs one full build/fix cycle with the agent team (architect → maker → reviewer + breaker → maker fixes → verifier → techwriter → healer), logging every step. Use when the owner asks to build a feature or version, or to run the team.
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
If the request is ambiguous or expensive to redo, show the owner the brief summary and wait for approval before step 2.

## 2. Build (maker)
Launch `my-agents:maker`. For large work, split it into a backend/core maker and a frontend maker. **Core first or in parallel only when the contract is already written**; the frontend maker builds only against `core-api.md`.
Keep the maker's **Tests needing update** list for step 5.

## 3. Check (in parallel)
- `my-agents:reviewer`: reads and reports (no edits).
- `my-agents:breaker`: attacks with its own ports and scripts.
- Optional: `my-agents:simplifier`, but only after the reviewer and breaker findings are fixed, never in parallel with the maker.

## 4. Fix (maker)
Give the maker all must-fix and should-fix findings (nits when cheap). Repeat steps 3-4 until there are no open must-fix or critical/high findings, or the owner accepts the risk in writing (record it in the profile's accepted-risks list).

## 5. Verify
Launch `my-agents:verifier` (or the unit / functional / regression testers the profile lists), passing the maker's **Tests needing update** list. Require the full report command from the profile.

## 6. Document
When user-visible behaviour changed, launch `my-agents:techwriter` (user docs, changelog, release notes).

## 7. Learn (healer)
Launch `my-agents:healer` at the end of every cycle. Give it your own lessons as orchestrator (what went wrong in coordination).

## 8. Close
- Fill in the `pending` token and runtime columns in `AGENT_LOG.md` from the runtime figures of each agent (see `agent-log`).
- Smoke check: build plus the fastest test suite.
- Commit with a message naming the version and the agents run; push only when the owner asked for it or the profile says so.
- Tell the owner: what was built, test counts, open findings and accepted risks, the healer's proposed changes, and the "Promote to my-agents" candidates.

## Coordination rules (learned)
- Give each agent everything it needs in its prompt: the task, the files, the previous report path, the ports, and the log path. Agents do not see this conversation.
- Never run two agents that edit the same files at the same time. Readers (reviewer, breaker, testers) can run in parallel with each other.
- After a container restart, check which reports exist on disk before relaunching; reports are written incrementally.
- One working directory only; if a git mirror exists, only the orchestrator syncs it.
