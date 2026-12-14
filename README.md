# my-agents: a reusable agent team for Claude Code

One plugin that holds my whole agent team: the roles, their shared knowledge (skills), the project templates, and the loop that makes them better after every project.

Each project chooses which roles it uses and adds its own facts in **one file**, `docs/project-profile.md`. Everything else comes from here.

## Install once (all projects)

```bash
claude plugin marketplace add zsoltkerecsen/my-agents
claude plugin install my-agents@zsoltkerecsen-agents
```

Update after pushing changes here: `claude plugin update my-agents@zsoltkerecsen-agents` (bump `version` in `.claude-plugin/plugin.json` first, or the update is skipped).

To develop the plugin locally without installing it: `claude --plugin-dir ./my-agents`, and use `/reload-plugins` after edits.

## Use in a project

1. `/my-agents:bootstrap-project <what the project is>` creates `docs/project-profile.md`, `docs/build-brief.md`, `docs/core-api.md`, `AGENT_LOG.md`, `docs/reports/` and a short `CLAUDE.md` pointer, and picks the roles.
2. `/my-agents:run-cycle <feature or version>` runs the team: architect → acceptance tests (red) → maker → CI gates → reviewer + breaker → maker fixes (max 3 rounds) → verifier → judge → techwriter → healer.
3. Call a single role directly: `@agent-my-agents:breaker attack the new invite flow`.

## The team

| Agent | Job | Edits code? |
|---|---|---|
| `architect` | Request → build brief + contract (`core-api.md`), requirement ids | Docs only |
| `maker` | Builds and fixes production code, contract first; hands over "Tests needing update" | Yes |
| `reviewer` | Read-only review: bugs, security, efficiency, drift, dead code | No |
| `simplifier` | Removes dead code and duplication without changing behaviour; proves it with tests | Yes, behaviour-neutral |
| `breaker` | Attacks: abuse, enumeration, flooding, leaks, crashes; proves each with a script or test | Only its own tests |
| `verifier` | Test lead: unit, rules, E2E, regression, load, coverage and requirement report | Only tests |
| `unit-tester` | Unit tests for pure logic (split-testing projects) | Only tests |
| `functional-tester` | Service flows and UI/E2E journeys | Only tests |
| `regression-tester` | One pinned test per fixed bug; build matrix | Only tests |
| `judge` | Independent, read-only acceptance verdict per requirement from real evidence, never the maker's account | No |
| `techwriter` | README, manuals, quick guides, changelog | Docs only |
| `healer` | Learns from the cycle; adds evidence-cited rules; proposes promotions to this repo | Profile and memories |

The **orchestrator** is the main session itself, driven by the `run-cycle` skill. The old **logger** agent became the `agent-log` skill, because every agent logs its own row and the main session fills in the token figures.

## The shared brain (skills)

| Skill | What it holds | Loaded by |
|---|---|---|
| `working-agreement` | Read the profile first, stay in your lane, honesty about runs, report format, logging, learning, safety | every agent |
| `coding-style` | Minimal, stable, secure, fast; pure logic separate; no dead code; stack notes, plus `references/` for C++, data migrations and infrastructure | architect, maker, reviewer, simplifier |
| `contract-first` | `core-api.md` as single source; doc → rules → UI → tests; "Tests needing update" | architect, maker, reviewer, verifier, judge |
| `acceptance-first` | Vertical slices; every requirement has a check; red end-to-end acceptance tests before the code; done means green | architect, maker, verifier, functional-tester, judge |
| `ci-gates` | Deterministic gates on every PR, gate order, branch protection, GitHub Actions template | judge, bootstrap, healer |
| `quality-metrics` | What is measured and where: diff coverage gate, `metrics/cycles.jsonl` per cycle, escaped-defect issues, CI health, mutation score; weekly dashboard on GitHub Pages | run-cycle, bootstrap, healer |
| `security-checklist` | 14 standing attack classes + `references/firebase-web.md`, `references/apple-swift.md` | architect, maker, reviewer, breaker |
| `testing-standards` | Test pyramid, determinism, known-issue markers, ports, traceability and coverage report | breaker, verifier, testers |
| `review-checklist` | What a review checks; must-fix / should-fix / nit | reviewer, simplifier |
| `agent-log` | `AGENT_LOG.md` format, appending safely, `pending` tokens, per-run only (never cumulative), `<developer>/<agent-type>` identifier, model column | everyone, by the working agreement |
| `run-cycle` | Orchestrator playbook (`/my-agents:run-cycle`) | you |
| `bootstrap-project` | Project setup and templates (`/my-agents:bootstrap-project`) | you |
| `heal` | The healer's method | healer |
| `promote-lessons` | Moves proven lessons from projects into this repo (`/my-agents:promote-lessons`) | you, in this repo |

## Where knowledge lives (the layers)

```
my-agents plugin (this repo)        generic roles + skills: true for every project
  └─ ~/.claude/agent-memory/<agent>/  each agent's own cross-project notes (memory: user)
       └─ docs/project-profile.md      one project's facts + "Project rules for agents"
            └─ docs/build-brief.md, docs/core-api.md   what to build / the contract
```

Project facts (paths, commands, ports, stack, never-touch list) never go into the agents; agents read them from the profile. That is what makes the same agents reusable.

## How the team learns

1. During work, each agent writes short lessons in its memory (`~/.claude/agent-memory/<agent>/MEMORY.md`).
2. At the end of each cycle the **healer** reads the log, reports and memories, adds evidence-cited rules to the project's profile, and lists general lessons under **Promote to my-agents** in `docs/reports/healer.md`.
3. Every so often, in this repo, run `/my-agents:promote-lessons <project path>`. Proven, general lessons go into the skills or agents; unproven ones wait in `lessons/inbox.md`. The version is bumped and `CHANGELOG.md` records the evidence.
4. `claude plugin update` and every project gets the smarter team.

Rules for the loop: every rule cites evidence; security, testing and honesty rules are only ever tightened, never weakened.

## Repo layout

```
.claude-plugin/plugin.json        manifest (bump version on each release)
.claude-plugin/marketplace.json   makes this repo installable as a marketplace
agents/                           the 12 roles
skills/                           the shared brain + templates
lessons/inbox.md                  lessons waiting for more evidence
sources/                          the original project-specific agents this team was distilled from
CHANGELOG.md
```

## Notes
- Plugin agents ignore `permissionMode`, `hooks` and `mcpServers` in frontmatter; add hooks in `hooks/hooks.json` if needed.
- Agents preload skills by the `my-agents:<skill>` name, and each agent also loads them by hand if preloading did not happen. Check with `claude --debug` the first time: a skill that is not found is skipped with a warning.
- `claude plugin validate .` warns that the root `CLAUDE.md` is not loaded as plugin context. That is intended: it is the guide for working on this repo.
