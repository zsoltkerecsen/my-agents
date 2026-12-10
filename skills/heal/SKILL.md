---
name: heal
description: The healer's method for improving the agent team after a cycle - gather evidence from the log, reports and agent memories, find recurring problems, add small evidence-cited rules to the project profile, and list generalizable lessons to promote into the my-agents plugin. Use after a work cycle or when agents keep repeating mistakes.
---

# Heal the team

## Evidence (read all)
- `AGENT_LOG.md`: failures, retries, long runs, `n/a` figures, repeated fix rounds.
- `docs/reports/*.md`: findings that a checklist would have prevented; issues found late; "not re-checked" items.
- The orchestrator's lessons passed in your prompt.
- `docs/reports/quality/report.md` or the dashboard's `summary.json` when present, and every GitHub issue labelled `escaped` since the last cycle: an escaped defect is the strongest evidence there is. For each one, name the gate, test or checklist item that would have caught it (`quality-metrics`).
- Agent memories: `~/.claude/agent-memory/*/MEMORY.md` (user scope) and `.claude/agent-memory/*/MEMORY.md` (project scope), when they exist.
- The current rules: `docs/project-profile.md` (**Project rules for agents**) and the plugin's agent and skill files (read-only; find them under `${CLAUDE_PLUGIN_ROOT}` or the installed plugin cache).

## Find
Recurring mistakes, missing instructions, wasted effort, unclear responsibilities, port or path conflicts, rules that turned out wrong, and problem classes discovered late (found by the reviewer, breaker or owner instead of being prevented by the maker).

## Change (small and concrete)
For each problem, choose the **strongest fix that works**, in this order, and say in the report why a stronger one was not possible:
1. a **CI gate** (lint rule, test, scanner setting; see `ci-gates`): it does not depend on an agent's attention;
2. a **pinned test** (regression or acceptance test);
3. an item in a **checklist skill** (`security-checklist`, `review-checklist`, `testing-standards`);
4. a **rule** for one role.

Then:
1. **Project-specific lessons** go into `docs/project-profile.md` under **Project rules for agents**, grouped by role: one rule, checklist item or clarified boundary per line, with its source in brackets, for example `[log 2026-11-19 18:15]` or `[breaker run 1 #3]`.
2. **General lessons** (true for any project of this kind) do not go into the plugin directly, because the installed plugin is a read-only cache. List them in the report under **Promote to my-agents**, each with: the target file in the my-agents repo (agent or skill), the exact text to add, and the evidence. The owner runs `/my-agents:promote-lessons` in the my-agents repo to apply them.
3. Trim agent memories: remove lines that are now rules, merge duplicates, and delete lines that proved wrong.

## Rules
- Every new rule must come from evidence; name the source.
- **Never weaken** security, privacy, testing or honesty requirements. Only add, clarify or tighten.
- Prefer one sharp rule over a paragraph. Remove rules that no longer apply (say why).
- **Maintain, do not only add**: before adding a rule, look for one it overlaps or conflicts with and merge them. If a role's section in the profile passes about 15 rules, condense it or move the detail into a skill reference.
- A rule is concrete and checkable: "every external HTTP call has a timeout and a test for the timeout path", not "be careful with error handling".
- Write `docs/reports/healer.md` with three tables: **Problems seen** (#, problem, evidence), **Changes made** (file, change, problems fixed), **Promote to my-agents** (target, text, evidence). Add a **Not changed** section listing what you deliberately left alone.
