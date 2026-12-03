---
name: coding-style
description: The owner's coding style and engineering principles - minimal, stable, secure, fast; few files and dependencies; pure logic separated from I/O; clear names; no dead code. Use when writing, reviewing or simplifying production code in any project.
user-invocable: false
---

# Coding style and principles

Apply these everywhere. The project profile's **Stack conventions** section adds language-specific rules (see the stack notes at the end of this file for defaults).

## Priorities, in order
1. **Correct and secure.** Security is enforced where it cannot be bypassed (server rules, backend, OS keychain), never only in the UI.
2. **Stable.** No crashes on bad input, empty data, offline or denied permissions. No partial writes: a multi-step write succeeds completely or not at all.
3. **Minimal.** The fewest files, dependencies and abstractions that do the job. No speculative features, no "might need later" options, no framework where a function will do.
4. **Fast.** No needless work on every render or request; no reading a whole table to filter in memory; bounded loops, batches and payloads.
5. **Clear.** Code reads top to bottom; a newcomer understands a function without opening five others.

## Structure
- Keep **pure logic** (calculations, validation, scoring, ids, parsing, formatting) in plain functions or types with no framework, database or network imports, so it can be unit-tested in isolation.
- Keep I/O (database, network, platform APIs) in a thin layer that calls the pure logic.
- One source of truth per concept: one helper, one constant, one contract (see `contract-first`). Do not duplicate logic; move it into one shared helper.
- Data contracts (shapes of stored and sent data) live in `docs/core-api.md`; code follows the contract.

## Writing code
- Small functions, early returns, shallow nesting. No force unwraps or `try!`-style crashes where a guard is easy.
- Names say what a thing is or does; no abbreviations except well-known ones.
- Comments only where the intent is not obvious from the code: why, not what. Delete comments that no longer match the code.
- Validate every external input (user, file, network) for type, size and format; treat downloaded data as untrusted.
- Every network request has a timeout; HTTPS only.
- User-supplied text reaches the UI only as text (no raw HTML injection) and exports only through an escaping helper.
- Dates and numbers: be explicit about time zone, locale and decimal separator; test midnight and daylight-saving edges.
- Errors: show a clear, specific message per failure; never map every error to one misleading message, and never leave a button stuck disabled.

## Housekeeping
- No dead code: unused functions, exports, files, assets, dependencies, feature flags and commented-out code are deleted (confirm with a project-wide search first; code used only by tests still counts as used).
- No debug prints or stale TODOs in committed code.
- Do not reformat files you are not otherwise changing; keep diffs reviewable.
- A build must succeed before a change is reported as done.

## Stack notes (defaults; the project profile can override)
Longer stack material lives in `references/`: `cpp.md` (C/C++), `data-migrations.md` (schema, migrations, queries), `infra.md` (CI/CD, IaC, containers). Read the one that matches the change.

- **Web (JS/React)**: modern ES modules, function components and hooks, 2-space indent; plain JS unless the profile says TypeScript; no CSS framework, state library or router library unless the profile adds one.
- **Firebase**: rules are the security boundary; `get` and `list` are separate decisions; batches max 500 writes (chunk at 450).
- **Apple (Swift/SwiftUI/SwiftData)**: no heavy work in `body`; `@Query` with predicates; SwiftData model changes need default values for new properties so stores migrate; secrets only in the Keychain.
