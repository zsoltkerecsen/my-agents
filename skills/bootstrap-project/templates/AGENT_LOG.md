# Agent work log

Every task done by the main session and its agents, oldest first. Append new rows at the end; never edit old rows. **One row is one run's own work — never cumulative session totals.**

- **Start**: local time (<time zone>).
- **Agent**: `<developer>/<agent-type>`, e.g. `zskerecsen/maker`. The developer slug comes from `docs/project-profile.md`.
- **Model**: the model the run used, e.g. `claude-opus-4-7`. `<configured> → <served>` when a fallback happened.
- **Running time**: wall clock for this one run (agent rows can overlap because agents run in the background).
- **New tokens**: input + output + cache-write tokens for **this one run** (not the session total). **Cached tokens**: cache-read tokens for this one run.
- **`pending`**: the agent cannot see its own usage; the main session fills it in with the per-run figures the runtime reports when the agent finishes. `n/a (<reason>)` when a figure is not available. Never estimate, and never substitute the session-wide running total.

| Start | Agent | Model | Task | Result | Running time | New tokens | Cached tokens |
|---|---|---|---|---|---|---|---|
