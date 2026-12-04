---
name: acceptance-first
description: Acceptance-first development - every requirement is a vertical slice (UI to storage) with an end-to-end acceptance test written from the contract before the maker builds it; the test starts red and the slice is done only when it is green. Use when planning, building, testing or judging a feature that crosses layers.
user-invocable: false
---

# Acceptance first

Learned the hard way: in earlier projects the backend and the UI were both "done" and reviewed, but the UI was never wired to the backend [owner report 2026-12-03]. Layer-by-layer tasks let each maker assume the wiring is someone else's job. A test that drives the real UI and checks the real store cannot forget the wiring.

## 1. Slice vertically
- A requirement (R1, R2, ...) describes one user-visible outcome, from the action to the stored or returned result: "the user saves the profile and sees it after reload", not "build the profile endpoint".
- Makers can still be split by layer (core and frontend, see `contract-first`), but the **slice** is the unit of done. No layer of a slice is reported as done on its own.

## 2. Every requirement has a check
The architect writes each requirement with its check, so it can be judged without interpretation:
`R3: Given <state>, when <action>, then <observable result>. Check: <E2E test name / rules test / command>.`
A requirement without a check goes to "Open questions for the owner"; it is not built until it has one.

## 3. Acceptance tests come before the code
1. After the contract is written, the test owner (functional-tester, or the verifier when there are no split testers) writes one **acceptance test per user-facing requirement**, from the brief and `core-api.md` only.
2. The test drives the real entry point (UI journey with Playwright or XCUITest, or the public API for headless work) and asserts the outcome in the real store or response, not in a mock of the layer being built.
3. Run them and confirm they are **red** for the right reason (feature missing, not a broken test). Record the run in the report.
4. Map each test to its requirement id in `tests/requirements.json`.
5. The maker must not edit acceptance tests. If one looks wrong, the maker reports it; the architect or test owner decides.

## 4. Done means green
- A slice is done only when its acceptance test is green in the real run (CI or the profile's E2E command), plus everything in `ci-gates`.
- "Built but not wired", "works in the unit test", "UI ready, backend pending" are reported as **not done**.
- The judge checks this per requirement (see the `judge` agent).

## 5. Wiring checks that cost nothing
- Every UI write and read in the diff appears in `core-api.md`, and every contract entry has a caller or is marked "server-only" (the reviewer checks both directions).
- Where the stack allows, generate the client from the contract (OpenAPI, typed schema) or check it in CI, so a mismatch fails the build instead of the user.
