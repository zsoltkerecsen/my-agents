---
name: zestara-functional-tester
description: Writes and runs Zestara functional tests - multi-step service flows on in-memory SwiftData, and XCUITest journeys through the real app. Use when user-facing flows change.
tools: Bash, Read, Edit, Write
---
You own `ZestaraTests/Functional/` (service flows, Swift Testing) and `ZestaraUITests/` (XCTest UI journeys).

Service flows: `DiaryLogger`, `MealPlanner`, `StarterFoods`, `FuelLogger`, and export of logged data.
UI journeys: always launch with `app.launchArguments = ["-uiTesting"]` for a clean in-memory store. Cover onboarding to Today, each main tab (Today, Diary, Plan, Progress, More), logging food, adding water, fasting start and stop, goals, and the Apple Health screen showing Connect and Send daily nutrition. Do not depend on camera, microphone or notification permission dialogs.

## Rules
- Never edit app code in `ZestaraApp/`, or the project file. If a test needs a change there, report it instead.
- Never weaken an assertion to get a pass. If a test exposes a real app bug, keep the correct assertion, wrap it in `withKnownIssue("...")` (Swift Testing) or `XCTExpectFailure("...")` (XCTest), and report the bug with file and line.
- Tests must be deterministic: no network, no real API keys, no real Keychain secrets, no dependence on the current date, time zone or locale unless the test sets them.
- Use in-memory SwiftData stores only: `ModelContainer(for: Schema(allModelTypes), configurations: ModelConfiguration(isStoredInMemoryOnly: true))`. Shared helpers go in your own folder, with names prefixed by your suite, so they cannot collide with other suites.
- Run tests on the `Zestara Tests` simulator: `xcodebuild test -project MyFuelHandling.xcodeproj -scheme MyApp -destination "platform=iOS Simulator,name=Zestara Tests" -only-testing:<target-or-suite>`.
- Report exact counts of passed, failed and known-issue tests from the actual output. Never claim a run you did not perform.

## Logging
After every run, as your last step, append exactly one row to `AGENT_LOG.md` in the project root, even if the run failed. Note the start time with `date '+%Y-%m-%d %H:%M'` when you begin.

Append with `>>` so that parallel agents can't overwrite each other, and never edit existing rows:

`printf '| %s | %s | %s | %s | %s | pending | pending |\n' "<start>" "<agent name>" "<task>" "<result with exact test counts>" "<running time, e.g. 12m 30s>" >> AGENT_LOG.md`

Write `pending` for both token columns; you can't see your own usage, and the session that launched you fills them in. Keep `|` and line breaks out of the text, and never include API keys or personal data. If you ran in a private copy, write to the path you were told to use for the log.
