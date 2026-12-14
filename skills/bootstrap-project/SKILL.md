---
name: bootstrap-project
description: Set up a project for the my-agents team - interview the owner, choose the roles the project needs, and create docs/project-profile.md, docs/build-brief.md, docs/core-api.md, AGENT_LOG.md, docs/reports/ and a CLAUDE.md pointer from templates. Use when starting a new project with the agent team, or adding the team to an existing repo.
disable-model-invocation: true
argument-hint: "[short description of the project]"
---

# Bootstrap a project for the agent team

Project: $ARGUMENTS

## 1. Learn the project
- If code exists: read the README, the package or build files, the folder layout, existing tests, CI files and any `.claude/agents/` (old project-specific agents are evidence: carry their project facts into the profile).
- Ask the owner only what you cannot find out yourself (one round, AskUserQuestion when available): the product goal, users, stack, languages (UI, docs, log), platforms, deployment target, privacy constraints, which roles they want, their **developer slug** for the agent log identifier (lowercase, no spaces, e.g. `zskerecsen`), and the **default model** the orchestrator should spawn subagents on (e.g. `claude-opus-4-7`).

## 2. Choose the roles
Default by project type; the owner can change it:

| Project type | Roles |
|---|---|
| Small web or Firebase app | architect, maker, reviewer, breaker, verifier, judge, techwriter, healer |
| Native mobile app | architect, maker, reviewer, simplifier, breaker, unit-tester, functional-tester, regression-tester, judge, healer |
| Library or CLI | maker, reviewer, simplifier, verifier, judge, healer |
| Prototype or spike | maker, verifier (light), healer |

## 3. Create the files from templates
Copy and fill these, removing sections that do not apply:
- `${CLAUDE_SKILL_DIR}/templates/project-profile.md` → `docs/project-profile.md` (fill in everything you know; mark unknowns `TODO(owner)`).
- `${CLAUDE_SKILL_DIR}/templates/build-brief.md` → `docs/build-brief.md`.
- `${CLAUDE_SKILL_DIR}/templates/core-api.md` → `docs/core-api.md`.
- `${CLAUDE_SKILL_DIR}/templates/AGENT_LOG.md` → `AGENT_LOG.md`.
- `${CLAUDE_SKILL_DIR}/templates/requirements.json` → `tests/requirements.json` (only when the verifier role is on).
- `${CLAUDE_SKILL_DIR}/../ci-gates/templates/ci.yml` → `.github/workflows/ci.yml` when the project is on GitHub and has no CI yet; replace the commands with the profile's and keep the gate order (`ci-gates`). Tell the owner to turn on branch protection with the gates required.
- Create `docs/reports/` with a `.gitkeep`.
- Quality metrics (`quality-metrics`): create an empty `metrics/cycles.jsonl`; copy `${CLAUDE_SKILL_DIR}/../quality-metrics/templates/quality-targets.json` → `docs/quality-targets.json`. On GitHub also copy `quality-report.yml` → `.github/workflows/`, `escaped-defect.yml` → `.github/ISSUE_TEMPLATE/`, and `${CLAUDE_SKILL_DIR}/../quality-metrics/scripts/quality_report.py` → `scripts/`; create the label with `gh label create escaped --color D73A4A --description "Bug found after merge"`, and tell the owner to set Settings › Pages › Source to "GitHub Actions" for the dashboard.
- Append `${CLAUDE_SKILL_DIR}/templates/CLAUDE.snippet.md` to the project's `CLAUDE.md` (create it if missing). It is short on purpose: it points to the profile.

## 4. Ports and commands
Give each agent that runs servers or emulators its own port set in the profile (verifier on the defaults, breaker on default+100 or similar). Fill in the real build and test commands; run the build once to confirm they work, and write what you saw.

## 5. Report
Tell the owner which files were created, which roles are on, where the quality dashboard will appear, the `TODO(owner)` items, and that `/my-agents:run-cycle <task>` starts the first cycle. Log the bootstrap in `AGENT_LOG.md`.
