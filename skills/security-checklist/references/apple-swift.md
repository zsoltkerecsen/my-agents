# Apple (Swift, SwiftUI, SwiftData, HealthKit): security and stability specifics

Source: myfuelhandling-mobile (Zestara).

Security and privacy
- API keys (for example an AI provider key) live only in the Keychain: never UserDefaults, logs, error text, exports, crash text or test fixtures.
- AI or other third-party requests send only what the feature needs (the chosen photo, the food words), never the diary, profile, Health data or location, and only when the feature is configured and consented (`isConfigured`-style gate).
- Compare what the code sends with `PrivacyPolicy` text and `PrivacyInfo.xcprivacy`; any mismatch is a finding.
- HealthKit: read and write only the types that the usage strings and the policy name; Health data never goes to AI or to exports the user did not request.
- Required usage strings (`NSCameraUsageDescription`, `NSMicrophoneUsageDescription`, `NSSpeechRecognitionUsageDescription`, Health) must be non-empty, or the OS kills the app. Pin them with a regression test.
- "Delete all my data" removes the store, Health sync state, keys, consents, saved links and scheduled notifications.
- User-entered links: only `https`, no `file://` or local network; downloaded data has a size limit.

Stability
- Crashes: force unwraps, `try!`, out-of-range indexes, `Int(_:)` on NaN or infinity, division by zero, empty collections.
- SwiftData: new stored properties need default values to migrate; never rename model types or stored properties without a migration; no partial writes when an import or sync fails halfway; `ModelContainer` failure is a launch `fatalError`, so pin it with a test.
- Concurrency: main-actor isolation, tasks outliving their view, double taps, re-entrant sync and export, background suspension.
- Dates: time zone changes, daylight saving, midnight, 12/24-hour settings, non-English locales and decimal commas.
- Permissions denied or not yet asked (camera, microphone, speech, Health, notifications), offline, slow network, server errors.
- Missing framework imports (for example Combine for `ObservableObject`) can compile on one platform and fail on another: build every supported platform.

Testing
- Swift Testing for logic; XCTest for UI. In-memory stores: `ModelContainer(for: Schema(allModelTypes), configurations: ModelConfiguration(isStoredInMemoryOnly: true))`.
- `URLProtocol` stubs for network; no real keys or Keychain secrets in tests.
- Known bugs: keep the correct assertion inside `withKnownIssue("<problem>")` (Swift Testing) or `XCTExpectFailure("...")` (XCTest).
- UI tests launch with a `-uiTesting` argument for a clean in-memory store, and never depend on permission dialogs.
