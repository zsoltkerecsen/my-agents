---
name: contract-first
description: Contract-first development - docs/core-api.md is the single source for data model, write contracts and pure-function signatures; contract changes flow doc → backend rules/lib → UI → tests, with a mandatory "Tests needing update" handoff. Use when designing, changing or implementing data models, APIs, rules or parallel backend/frontend work.
user-invocable: false
---

# Contract first

Learned the hard way (winetasting cycle 1): backend and frontend worked in parallel, the contract doc drifted, the UI was adapted twice, and intentional changes broke tests without warning.

## The contract file
`docs/core-api.md` is the single source of truth for:
- the data model (collections/tables/entities, fields, types, size limits, who may read and write them);
- write contracts (the exact shape of every write or request: batches, required keys, server-side checks);
- signatures and behaviour of the pure logic functions (inputs, outputs, edge cases);
- presentation or protocol cues other parts depend on.

The template is in the `bootstrap-project` skill (`templates/core-api.md`).

## The order of every change
1. **Doc first**: change `docs/core-api.md` (the architect, or the maker when no architect runs). Mark the section with the version.
2. **Enforcement**: then the backend, server rules and pure logic library.
3. **UI**: then the client code. The UI never invents a write, endpoint or field that is not in the contract. A missing contract is **reported, not guessed**.
4. **Tests**: the verifier updates tests to the new contract.

## Handoff: "Tests needing update"
Every maker report ends with a **Tests needing update** list: each existing test (file and test name) that an intentional contract change will break, and the new expected behaviour. Write "none" if there are none.
- The verifier updates exactly those tests first.
- Any other test that breaks is a **regression** and is reported as a production bug, not "fixed" in the test.

## Review against the contract
The reviewer checks for drift: every write in the UI matches a contract; every contract is enforced in rules/backend; the signatures in the doc match the code.
