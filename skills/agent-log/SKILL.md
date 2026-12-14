---
name: agent-log
description: How every agent run is recorded in the project's AGENT_LOG.md - one appended table row per run, each row is only that one agent's own work (never cumulative session totals). Columns include a developer/agent identifier and the model the run used. Use at the end of any agent run, and in the main session after each subagent finishes to fill in runtime figures.
user-invocable: false
---

# Agent log

Every task done by the main session or an agent gets one row in `AGENT_LOG.md` at the project root (the profile can rename it). Create it from the template in the `bootstrap-project` skill if it is missing.

**One row = one run's own work.** Never write cumulative session totals, and never roll several agent runs into one row. If the main session spawned three subagents, that is three rows plus the main session's own row for the orchestration work it did itself.

## Columns
`| Start | Agent | Model | Task | Result | Running time | New tokens | Cached tokens |`

- **Start**: `date '+%Y-%m-%d %H:%M'` in the time zone the file header names. Note it when the run begins.
- **Agent**: `<developer>/<agent-type>`, e.g. `zskerecsen/maker`, `zskerecsen/reviewer`, `zskerecsen/main-session`. The developer slug comes from the `Developer` field in `docs/project-profile.md` (lowercase, no spaces). Keep the agent-type stable across projects (`maker`, `reviewer`, `breaker`, `verifier`, `unit-tester`, `functional-tester`, `regression-tester`, `techwriter`, `simplifier`, `architect`, `healer`, `main-session`).
- **Model**: the model that actually ran the turn, e.g. `claude-opus-4-7`, `claude-sonnet-5-5`, `claude-haiku-5-5`. Write the exact model ID the runtime reports, not a marketing name. If a mid-run fallback happened, write `<configured> → <served>` (e.g. `claude-opus-4-7 → claude-sonnet-5-5`). `n/a (<reason>)` only when the runtime genuinely did not report one.
- **Task**: a few words.
- **Result**: the outcome with exact numbers (test counts, findings by severity, files changed). For failures, say what failed.
- **Running time**: wall clock, for example `12m 30s`. This is only the time this one agent ran, not the whole cycle.
- **New tokens / Cached tokens**: **this agent's own usage for this run**, never the parent session's cumulative figure. An agent cannot see its own usage, so it writes `pending`. When the agent finishes, the main session replaces `pending` with the figures the runtime reports for **that single subagent run** (the `usage` field on the Agent/Task tool result, or the delta on `get_session` taken just for that run — never the session-wide running total). If the runtime reports a single total, write `<n> (total)` and `n/a` for cached. If a figure is lost (for example after a container restart), write `n/a (<reason>)`. Never estimate.

## Developer identifier
The profile's `Developer` field gives the first half of the agent slug. If the profile does not have it yet, add it during `bootstrap-project` or on first log write: one lowercase slug, no spaces, usually the owner's given name or handle (e.g. `zskerecsen`). This makes the log readable across projects that share the same agent team and a shared log collector.

## Model identifier
Each agent writes the model it ran on. Subagents normally inherit the orchestrator's model unless the orchestrator overrode it via the Agent tool's `model` parameter. If unsure, call `get_session` (claude-code-remote MCP) with `session_id` omitted to read `session_context.model` and `external_metadata.last_served_model`; for a subagent, read these from the result of the Agent tool call that spawned it when the runtime reports them. Prefer the served model over the configured one when they differ.

## How to append (agents)
Append with `>>`, so parallel agents cannot overwrite each other, and never edit existing rows:

```bash
printf '| %s | %s | %s | %s | %s | %s | pending | pending |\n' \
  "<start>" "<developer>/<agent-type>" "<model>" "<task>" "<result>" "<running time>" \
  >> AGENT_LOG.md
```

Keep `|` and line breaks out of the text. Never write API keys or personal data. If you ran in a private copy or worktree, append to the log path the orchestrator gave you.

## How the main session fills in `pending`
After each subagent returns, the orchestrator replaces that one row's `pending` cells with the figures the runtime reported for that single run. Match the row by `Start` + `Agent` + `Task`. Do **not** read the session-wide running token count and write that: it includes the orchestrator's own context, every other subagent spawned so far, and every tool result the main thread processed, which is exactly the "cumulative" number this skill forbids.

If the runtime only exposes a total, write it as `<n> (total)` and put `n/a` in `Cached tokens`. If no figure is available at all, write `n/a (<reason>)`. Never estimate.

The log is evidence for the healer: write results that a later reader can learn from ("2 high findings: PIN squatting, list dump"), not "done".
