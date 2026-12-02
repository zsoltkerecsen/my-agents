---
name: security-checklist
description: Standing security, privacy and abuse checklist - access rules, squatting, enumeration, Unicode/homoglyph names, unbounded input, flooding and quota, XSS, secrets, data leaving the device, deletion. Use when writing, reviewing or attacking any code that stores data, handles users, or talks to a network.
user-invocable: false
---

# Security and abuse checklist

Every class below was found late in a real project, after the code "worked". Check each one explicitly: the maker while building, the reviewer while reading, the breaker while attacking. Reports must say which classes were checked and found fine.

## Generic classes (all stacks)
1. **Read vs list**: can someone list or dump a whole collection or table when they should only read one record? Decide single-read and list separately and justify every list.
2. **Authorization per write**: can a user write as someone else, change their own score or role, or write in a locked, draft or finished state? Is every rule tied to the owner's identity?
3. **Squatting of unique keys** (PINs, user names, invite codes, slugs): unlimited creation? Old keys released on rename? Keys tied to their owner in the same transaction?
4. **Enumeration**: can secrets (invite-only items, codes, ids) be discovered by scanning short ids or PINs? Use long random ids for anything secret.
5. **Names and text (Unicode)**: client and server give the same result for NFKC, NBSP, ZWSP, U+3000, `ſ`, `İ`/`ı`, `ß`, Kelvin/Angstrom signs, full-width, Cyrillic/Greek homoglyphs, emoji and newlines. Server-side lower-casing may not be Unicode-safe: test a non-ASCII upper-case key such as `Szabó Éva` end to end.
6. **Unbounded input**: every user-written field has a type and size limit; lists and maps have bounded sizes; batch sizes are bounded; timestamps are set by the server; files have a size cap and are rejected cleanly when malformed, binary, huge or wrongly encoded.
7. **Flooding and quota**: what happens with 500 bots, repeated heartbeats or renames, or a read loop? Note the mitigation (rate limit, App Check, captcha, toggle) or record an accepted risk.
8. **Injection and XSS**: user text reaches the UI only as text; exports (CSV) go through an escaping helper (formula injection: `=`, `+`, `-`, `@`); no string-built queries or shell commands.
9. **Secrets**: never in the repo, logs, error messages, exports, crash text or fixtures. Mobile: Keychain only. Web: only public config on the client.
10. **Data leaving the device or server**: compare what the code actually sends (AI APIs, analytics, third parties) with the privacy policy and privacy manifests; report any mismatch. Send the minimum, only after consent.
11. **Network**: HTTPS only; every request has a timeout; user-entered URLs cannot reach `file://`, localhost or the local network.
12. **Delete my data**: account or data deletion removes everything personal (store, sync state, keys, consents, scheduled notifications, caches).
13. **Error handling**: failures do not leak internals, do not leave inconsistent partial writes, and show a specific message.
14. **Concurrency**: double taps, re-entrant sync or export, tasks outliving their screen, races between realtime listeners and writes.

## Stack references
Read the one that matches the project's stack:
- Firebase (Firestore rules, Auth, web clients): [references/firebase-web.md](references/firebase-web.md)
- Apple (iOS/visionOS, SwiftUI, SwiftData, HealthKit): [references/apple-swift.md](references/apple-swift.md)

Add a new reference file here when a new stack appears (the healer or promote-lessons does this).
