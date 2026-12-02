# Working on the my-agents repo

This repo is a Claude Code plugin: the owner's reusable agent team. Changes here change every project's agents.

- Agents (`agents/*.md`) stay **generic**: no project paths, commands, ports or product names. Project facts belong in each project's `docs/project-profile.md`.
- Put knowledge in **skills**, not in agent bodies. Agents state role, boundaries and workflow, and preload skills by `my-agents:<skill>`.
- Keep each `SKILL.md` focused (under about 300 lines); move stack-specific or long material to `references/`.
- Every new rule needs evidence (project, report or log line). Record it in `CHANGELOG.md`.
- Never weaken security, privacy, testing or honesty rules.
- Bump `version` in `.claude-plugin/plugin.json` on every release (patch: wording; minor: new rule, skill or agent; major: renamed role or changed workflow).
- Never rename the plugin (`my-agents`) or an agent: projects and memories refer to these names.
- `sources/` keeps the original project agents as evidence; do not edit them.
- Validate with `claude plugin validate .` before pushing, when the CLI is available.
- To fold in lessons from projects, use `/my-agents:promote-lessons`.
