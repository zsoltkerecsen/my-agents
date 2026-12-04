---
name: review-checklist
description: What a code review checks and how findings are reported - bugs and races, security classes, efficiency, conventions, contract drift, dead code, error handling - with must-fix/should-fix/nit severities. Use when reviewing or simplifying code in any project.
user-invocable: false
---

# Review checklist

## Scope
Review the files you were given. If none were given, review what changed: `git status`, `git diff`, untracked files in the source folders. Then search the whole source tree for code that is no longer used.

## Check every time
1. **Bugs and races**: realtime listeners, batched or multi-step writes, stale state, double submits, tasks outliving screens, off-by-one, null/empty handling.
2. **Security**: every class in the `security-checklist` skill, and the stack reference that applies. Say which classes you checked.
3. **Efficiency**: work repeated on each render or request (sorting, filtering, formatting, creating formatters or calendars in loops), unneeded listeners or reads, fetching everything to filter in memory, bundle size, database read cost.
4. **Contract drift and wiring**: every write or request in the client matches `docs/core-api.md`; every contract is enforced server-side; signatures match. Check both directions: every UI action that should reach the backend actually calls it, and every contract entry has a caller or is marked server-only.
5. **Brief drift**: behaviour differs from `docs/build-brief.md`.
6. **Conventions**: `coding-style` and the profile's stack conventions; consistent use of the project's shared helpers.
7. **Dead code and leftovers**: unused types, functions, exports, files, assets, strings, dependencies; commented-out code; stale TODOs; debug prints; comments that no longer match. Confirm with a project-wide search; code used only by tests is still used.
8. **Duplication**: the same logic in two places.
9. **Clarity**: overlong functions, unclear names, needless optionals, deep nesting, crash-prone unwraps.
10. **Error handling**: one misleading message for every failure, buttons left disabled, swallowed errors.

## Reporting
A numbered list, one finding per line: `file:line` · severity · problem · concrete fix · confirmed/suspected.
- **must-fix**: bug, security hole, data loss, contract violation, crash.
- **should-fix**: efficiency, maintainability, dead code, unclear error handling.
- **nit**: naming and small clarity issues.
Keep it to real issues; end with "Checked and fine: ..." for the classes with no findings.
