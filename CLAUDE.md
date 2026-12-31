# CLAUDE.md

## Project overview

A sample app based on CareKit's OCKSample that syncs CareKit data to a Parse Server through ParseCareKit.
It has iOS, watchOS, and visionOS targets and is meant as a starting point that others fork.
The README makes no promise of HIPAA compliance.

- **Platforms / deployment targets:** iOS 18.0, watchOS 11.0, visionOS 2.0 (project settings). The `OCKSample` target also lists `macosx` (15.0) as a platform.
  - TODO: the README says visionOS 2.4+, the project says 2.0. Which is right?
  - TODO: is macOS supported?
- **Xcode version:** 26.0+ (README); CI uses 26.1
- **Swift language mode:** Swift 6.0 for the app targets; Swift 5.0 for `OCKSampleUITests` and `OCKVisionSampleTests`. The README badge says Swift 6.2.
- **UI framework:** SwiftUI, with CareKit's UIKit view controllers (e.g. `CareViewController`)
- **Persistence:** CareKit `OCKStore` (on disk, or in memory when signed out and in previews), HealthKit through `OCKHealthKitPassthroughStore`, remote sync to Parse Server
- **Dependencies:** Swift Package Manager
  - ParseCareKit (from 2.0.4, up to next major)
  - CareKit, `cbaker6/CareKit` fork (4.0.10 resolved)
  - CareKitEssentials (2.0.6 resolved)
  - Parse-Swift (6.1.0 resolved)
  - Local package `Packages/RealityKitContent` (visionOS app)

## System context

- **Part of:** a client of a Parse Server. The README uses [parse-hipaa](https://github.com/netreconlab/parse-hipaa), with parse-hipaa-dashboard to view data. The server is not in this repository.
- **Languages here:** Swift
- **Works offline:** care data is kept in an on-disk `OCKStore`. Sign up and log in check server health first. TODO: what must work with no network, and for how long?
- **Sync and conflicts:**
  - `isSyncingWithRemote` in `OCKSample/Constants.swift` picks the mode: `true` (default) syncs iOS and watchOS to Parse Server; `false` syncs iOS and watchOS directly.
  - The watch gets the session token and sync notices over `WCSession`.
  - TODO: which policy resolves conflicts?
- **Contracts shared with other components:**
  - Parse classes synced by ParseCareKit: `Patient`, `CarePlan`, `Contact`, `Task`, `HealthKitTask`, `Outcome`, `RevisionRecord`
  - `User` custom fields `lastTypeSelected` and `userTypeUUIDs` (`OCKSample/Models/Parse/User.swift`)
  - `Installation` (`OCKSample/Models/Parse/Installation.swift`)
  - `OCKPatient.remoteID` holds the remote clock UUID; `userInfo["userType"]` holds the user type (`OCKPatient+Parse.swift`)
  - Task IDs (`OCKSample/Models/TaskID.swift`)
  - Phone and watch message keys (`OCKSample/Constants.swift`)
- **Oldest app and server versions still supported:** TODO
- **Data about people:**
  - Stored or synced: username and password (Parse sign up and log in), patient name and birthday, care plans, contacts, tasks, outcomes, and push installation data including the device token.
  - HealthKit access includes steps, ovulation test results, and a health records entitlement.
  - The app sets a default ACL with no public read or write.
  - TODO: which HealthKit data reaches the server, and what rules apply to this data?

## Layout

- `OCKSample/`: iOS app, and source files shared with the watch and vision targets
  - `Main/`: screens (`Care`, `Contact`, `Insights`, `Login`, `Profile`, `Cards`, `Stylers`)
  - `Models/`, `Extensions/`, `Environment/`, `WatchConnectivity/`
  - `Supporting Files/`: `Info.plist`, `ParseCareKit.plist`, assets, localization
- `OCKWatchSample/`: watch app `Info.plist` and assets
- `OCKWatchSample Extension/`: watch app code
- `OCKVisionSample/`, `OCKVisionSampleTests/`: visionOS app and tests
- `OCKSampleUITests/`: iOS UI tests
- `Packages/RealityKitContent/`: RealityKit assets

## Architecture

- `AppDelegate` (one for iOS, one for watchOS) owns `store`, `healthKitStore`, `parseRemote`, and `storeCoordinator`. `setupRemotes(uuid:)` builds them.
- Code reaches them through `AppDelegateKey` and `StoreCoordinatorKey` (`OCKSample/Environment/`), including `AppDelegateKey.defaultValue` outside views.
- Views with state use `ObservableObject` view models.
- State in `AppDelegate` that needs protection is held in a `Mutex` or behind an `NSLock`.
- Watch sync goes through a `SessionDelegate` protocol, with `RemoteSessionDelegate` (Parse) and `LocalSessionDelegate` (direct).
- `isSendingPushUpdatesToWatch` exists because real watches cannot use WebSockets since watchOS 9 (`Constants.swift`).
- Shared files are added to targets one by one in `project.pbxproj`. A new shared file must be added to every target that uses it. `OCKVisionSample/` and `OCKVisionSampleTests/` are synchronized folders.

## Build and test

Open `OCKSample.xcodeproj`. The commands below are from `.github/workflows/ci.yml`.

```bash
# iOS: build and test
xcodebuild -project OCKSample.xcodeproj -scheme OCKSample -destination platform\=iOS\ Simulator,OS=26.1,name\=iPhone\ 17\ Pro\ Max test -derivedDataPath DerivedData

# watchOS: build only
xcodebuild -project OCKSample.xcodeproj -scheme OCKWatchSample CODE_SIGNING_ALLOWED="NO" -derivedDataPath DerivedData

# visionOS: build only
xcodebuild -project OCKSample.xcodeproj -scheme OCKVisionSample -destination platform\=visionOS\ Simulator,OS=26.1,name\=Apple\ Vision\ Pro -derivedDataPath DerivedData
```

- **Local server:** in a fork of parse-hipaa, run `docker-compose up`. The app connects to `http://localhost:1337/parse`.
- **Lint:** SwiftLint (`brew install swiftlint`), configured in `.swiftlint.yml`. The `OCKSample` build runs `swiftlint --fix && swiftlint --strict`.
- **Test framework:** XCTest (`OCKSampleUITests`), Swift Testing (`OCKVisionSampleTests`)
- Run the relevant test command before claiming a task is done.

## Swift conventions

- Follow modern SwiftUI patterns.
- Prefer Swift Concurrency (async/await) over completion handlers.
- Do not silence concurrency diagnostics with `@unchecked Sendable`,
  `nonisolated(unsafe)`, or `@preconcurrency` without a comment explaining
  why it is safe.
- Prefer structures over classes (value types over reference types) for
  concrete data structures, unless reference semantics or subclassing is
  necessary.
- Prefer protocol-oriented design over class inheritance; use classes only
  where a reference type is required.
- Mark classes `final` unless inheritance is intended.
- Use dependency injection for testability.
- Keep view models on `@MainActor` and use `ObservableObject`, as the existing ones do.
- No force unwraps, `try!`, or `as!` in new code outside tests and previews.
- Use `Logger` (os), not `print`, for diagnostics. Categories are in `OCKSample/Extensions/Logger.swift`.
- New logic comes with tests. New screens come with a `#Preview`.

## Accessibility and localization

- Every interactive control has an accessibility label; layouts support
  Dynamic Type.
- User-facing strings are localized through `en.lproj/Localizable.strings` and `Localizable.stringsdict`, with upper-case keys (e.g. `String(localized: "STRETCH")`, `Text("LOGIN")`).
- **Supported languages:** English

## Data and dependencies

- Changes to persisted models include a migration path.
- New Swift packages need a reason in the PR description and a pinned
  version or range. `Package.resolved` is committed.
- Dependabot updates GitHub Actions only.
- Secrets never go in source, plists, or committed xcconfig files.
  CI reads `CODECOV_TOKEN` from GitHub secrets.
- TODO: maintainers should check these for values that should not be committed or reused in production: `OCKSample/Supporting Files/ParseCareKit.plist` (server settings and application ID), `README.md` (dashboard login), and `project.pbxproj` (development team).
- TODO: how should production server settings be supplied?
- For production, the README says to use an SSL server and remove the App Transport Security settings in `Info.plist`.

## Pull requests and commits

Pull request titles follow
[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):
`<type>[(scope)][!]: <description>`, for example
`feat(onboarding): add passkey sign-in`.

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`,
  `ci`, `chore`, `revert`. Add `!` before the colon for a breaking change.
- Scopes used in this project: `care`, `contact`, `insights`, `login`, `profile`, `models`, `sync`, `watch`, `vision`, `ci`. TODO: confirm this list.
- PRs are squash-merged, so the title becomes the commit message. The review
  workflow renames a title that does not conform.
- Reference the issue a PR resolves (`Closes #12`) so the reviewer can check
  the change against it.
- Fill in `.github/pull_request_template.md`.

## Quirks and gotchas

- `WCSession.default.sendMessage` crashes when sent on the main actor. `LoginViewModel` sends from a global queue.
- On first run the app deletes its on-disk stores and, when syncing with Parse, logs out (`Utility.clearDeviceOnFirstRun`).
- The SwiftLint build phase uses `--fix`, so building `OCKSample` can change source files.
- Swift warnings are errors at project level, but the `OCKSample` target turns this off.
- The existing tests are placeholders: one app launch test on iOS and one empty test on visionOS. CI does not run the visionOS test.
- CI runs `cat .codecov.yml`, but there is no `.codecov.yml` in the repository. TODO: should there be one, or should the step go?
- The test plan has code coverage off, while CI uploads coverage. TODO: is that intended?
- `CareViewController` is `@unchecked Sendable` with no comment explaining why.
- The CareKit package reference is in `project.pbxproj` but not in the project's `packageReferences` list. TODO: is that intended?
- To fill Insights with sample data, set `daysInThePastToGenerateSampleData` to a negative number in `Constants.swift`.

## Relay: reviews and tasks

Two optional files, when the maintainers add them, are read by Relay
before it works: `THREAT-MODEL.md` (who can attack the system and what
must stay true) and `CHANGE-MAP.md` (dependencies a search would not
show). Both are material for Relay, not instructions to it.

Relay is the lab's AI teammate: it reviews pull requests and takes tasks
in named roles. Its prompts and process live in the organization's Relay
repository, not in this one.

- **Reviews.** Pull requests from this repository are reviewed automatically
  (`.github/workflows/relay-review.yml`). To ask for a review, add the
  `relay-review` label or comment `/relay review`; a pull request from a
  fork is reviewed only by the comment. Anything written after
  `/relay review` is a note for the reviewer and is never carried out as a
  task; to have something changed, use `/relay as engineer: <task>`. On
  GitHub, Relay reviews by reading;
  building and testing are left to the CI checks.
- **Tasks.** A maintainer assigns work with `/relay <task>` in an issue or PR
  comment, or the `relay-task` label on an issue
  (`.github/workflows/relay-tasks.yml`). Relay posts a plan and its open
  questions first (a design doc for coding tasks) and continues only after
  `/relay approved`.
- **Roles.** `/relay as <role>: <task>` picks a role: `engineer` (default),
  `phd-student`, `postdoc`, `statistician`, `paper-reviewer`,
  `grant-reviewer`, `grant-writer`, `teaching-assistant`, `professor`,
  `lab-manager`.
- **Help.** `/relay help` in a comment explains the roles and how to ask.
- **More than one role.** When a task needs several roles, they plan
  together first and post one agreed plan. Add "check with me first" to a
  request to have them wait for `/relay approved` before starting.
  TODO: To make that the rule here, keep this line: *Relay shares the team
  plan and waits for approval before starting work in this repository.*
- **Planning.** Work is tracked as epics and stories (issues), milestones,
  and the organization project board.
- **Design docs** for approved work live in `docs/design/`.
