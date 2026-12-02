---
name: agent-log
description: How every agent run is recorded in the project's AGENT_LOG.md - one appended table row per run with start time, agent, task, result, running time and token columns. Use at the end of any agent run, and in the main session after each agent finishes to fill in runtime figures.
user-invocable: false
---

# Agent log

Every task done by the main session or an agent gets one row in `AGENT_LOG.md` at the project root (the profile can rename it). Create it from the template in the `bootstrap-project` skill if it is missing.

## Columns
`| Start | Agent | Task | Result | Running time | New tokens | Cached tokens |`

- **Start**: `date '+%Y-%m-%d %H:%M'` (state the time zone in the file header). Note it when you begin.
- **Agent**: your agent name, or `main session`.
- **Task**: a few words.
- **Result**: the outcome with exact numbers (test counts, findings by severity, files changed). For failures, say what failed.
- **Running time**: wall clock, for example `12m 30s`.
- **New tokens / Cached tokens**: an agent cannot see its own usage, so it writes `pending`. The main session replaces `pending` with the figures the runtime reports when the agent finishes. If the runtime reports a single total, write `<n> (total)` and `n/a` for cached. If a figure is lost (for example after a container restart), write `n/a (<reason>)`. Never estimate.

## How to append (agents)
Append with `>>`, so parallel agents cannot overwrite each other, and never edit existing rows:

```bash
printf '| %s | %s | %s | %s | %s | pending | pending |\n' "<start>" "<agent>" "<task>" "<result>" "<running time>" >> AGENT_LOG.md
```

Keep `|` and line breaks out of the text. Never write API keys or personal data. If you ran in a private copy or worktree, append to the log path the orchestrator gave you.

The log is evidence for the healer: write results that a later reader can learn from ("2 high findings: PIN squatting, list dump"), not "done".
