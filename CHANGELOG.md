# Changelog

## 1.0.0 – 2026-12-02
First version, distilled from two projects' agent teams:
- **winetasting** (`sources/winetasting/`): specialist, reviewer, breaker, verifier, techwriter, logger, healer, and the cycle-1 healer report.
- **myfuelhandling-mobile / Zestara** (`sources/myfuelhandling-mobile/`): breaker, reviewer (cleanup), unit, functional and regression testers.

What changed in the distillation:
- Project facts (paths, commands, ports, product rules) moved out of the agents into a per-project `docs/project-profile.md` (template in `bootstrap-project`).
- Shared rules became skills: `working-agreement`, `coding-style`, `contract-first`, `security-checklist` (with Firebase and Apple references), `testing-standards`, `review-checklist`, `agent-log`.
- New roles: `architect` (the brief and contract work the orchestrator did by hand) and `simplifier` (Zestara's editing reviewer, separated from the read-only `reviewer`).
- `specialist` renamed `maker`. `logger` became the `agent-log` skill.
- Orchestration became the `run-cycle` skill; project setup became `bootstrap-project`; the healer's method became `heal`, plus `promote-lessons` for this repo.
- Every agent has `memory: user` so lessons carry across projects.
