# Agent work log

Every task done by the main session and its agents, oldest first. Append new rows at the end; never edit old rows.

- **Start**: local time (<time zone>).
- **Running time**: wall clock. Agent rows can overlap because agents run in the background.
- **New tokens**: input + output + cache-write tokens. **Cached tokens**: cache-read tokens.
- **`pending`**: the agent cannot see its own usage; the main session fills it in when the agent finishes. `n/a (<reason>)` when a figure is not available. Never estimate.

| Start | Agent | Task | Result | Running time | New tokens | Cached tokens |
|---|---|---|---|---|---|---|
