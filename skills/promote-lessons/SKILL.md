---
name: promote-lessons
description: Promote proven lessons from project healer reports and agent memories into the my-agents plugin itself (agents, skills, references), version it and record the change. Use only inside the my-agents repository, when the owner wants the team's shared brain updated.
disable-model-invocation: true
argument-hint: "[path to a project, or to a healer.md report]"
---

# Promote lessons into the team brain

Run this inside a checkout of the my-agents repository.

Sources: $ARGUMENTS (one or more project paths or `healer.md` files). If none is given, ask for them. Also read `lessons/inbox.md` in this repo and the owner's agent memories in `~/.claude/agent-memory/*/MEMORY.md`, when they exist.

## Steps
1. Collect every **Promote to my-agents** row and every memory line that is not project-specific.
2. For each candidate decide:
   - **Generic for all projects** → the matching skill (`working-agreement`, `coding-style`, `contract-first`, `security-checklist`, `testing-standards`, `review-checklist`, `agent-log`, `run-cycle`, `heal`) or the role's agent file.
   - **Generic for one stack** → a reference file, for example `skills/security-checklist/references/<stack>.md`; create it if the stack is new.
   - **Project-specific** → reject (it belongs in that project's profile).
   - **Unproven, or seen once** → park it in `lessons/inbox.md` with its evidence.
3. Edit with the smallest change that captures the rule. Keep each SKILL.md under about 300 lines, and move detail into reference files.
4. Never weaken security, privacy, testing or honesty rules. When two rules conflict, keep the stricter one and note it in the changelog.
5. Add a line to `CHANGELOG.md` (date, what changed, source project and evidence), and bump `version` in `.claude-plugin/plugin.json`: patch for wording, minor for a new rule, skill or agent.
6. Run `claude plugin validate .` if the CLI is available.
7. Show the owner the diff summary. Commit; push only when the owner asks.
