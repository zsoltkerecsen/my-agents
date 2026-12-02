# Firebase + web: security specifics

Source: winetasting (cycles 1-5, about 470 breaker cases).

- `allow read` also grants `list`. Write `allow get` and `allow list` separately; every `list` needs a reason (it found a whole-collection dump of `events`).
- Unique claims (PINs, names, invite codes) live in their own docs keyed by the normalized value and are created in the **same batch** as the owner doc, checked with `getAfter()` / `existsAfter()`. Release the old key on rename in the same batch.
- Rules `lower()` is not Unicode-safe for every letter; the normalized key must be computed identically in JS (`validName` / `nameKey`) and checked in rules. Keep a parity test block.
- Every guest-written field: type check, `size()` limits on strings, lists and maps; `timestamp == request.time`; maps with bounded keys (`keys().hasOnly([...])`).
- Batches: Firestore maximum 500 writes; chunk at 450.
- Unpublished results, answers and secrets must not be readable before the publish flag; check that rules, not the UI, hide them.
- Admin role cannot be self-granted; admin membership docs are written only by existing admins.
- App Check plus a walk-in or registration toggle mitigates bot flooding; record it as an accepted risk when it is off.
- Read-quota exhaustion: realtime listeners on large collections, listeners re-created on each render, unbounded queries without `limit()`.
- Test against the emulator with `@firebase/rules-unit-testing` or the emulator REST API with emulator tokens. Give each agent its own emulator ports (see the project profile) so verifier and breaker can run in parallel.
- Device or session replacement: a uid change plus a permanent listener error can show false "signed in elsewhere" states; handle listener errors explicitly.
