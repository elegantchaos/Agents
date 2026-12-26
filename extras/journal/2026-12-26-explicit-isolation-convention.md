# Explicit Isolation Convention

Sam asked whether Swift targets should default to the main actor or keep the language's default, and whether isolation should be written out. After a look at the existing projects, a trial on Stack and the Swift Evolution discussions, he chose the language default with explicit annotations, `@concurrent` for work that must leave its caller's actor, and Swift 6.4 as the minimum everywhere. The convention is in [isolation.md](../../plugins/swift/skills/concurrency/references/isolation.md).

## Why

- **Readable from the source.** A reader who does not know a target's settings will assume Swift's. A main-actor default breaks that assumption permanently. Bookish and AppTemplate had already chosen nonisolated by default, partly for this reason.
- **Approachable Concurrency is also a departure from the default,** because it changes where unmarked `async` functions run. It is meant to become the default in a later language mode, and Swift 6.4's package template turns it on. The rule "if it matters where code runs, the source says so" covers the difference until then.
- **`nonisolated` on ordinary types was considered and rejected.** It changes nothing under the language default, and the compiler cannot report it when it is missing.

## Trial On Stack

Stack's package defaults to the main actor. A scratch copy was built with that default removed, along with the experimental `SendableProhibitsMainActorInference` feature. All 15 targets built on macOS after 31 changed lines: 22 `@MainActor`, 7 `Sendable` and 2 static defaults. 49 uses of `nonisolated` could then be deleted. The test build stopped at `MockTipJarStore`, a main-actor mock of a nonisolated protocol, and was not taken further. No tests were run and iOS was not built. Stack itself is unchanged.

Stack's instructions already ask for `@MainActor` on UI-facing types, and several lacked it. Its default supplied the isolation, so nothing reported the omission. Without the default, the compiler reported some of them; `SheetController` built without a complaint.

## Checked With Swift 6.4.4

- `ApproachableConcurrency` enables `NonisolatedNonsendingByDefault` and `InferIsolatedConformances` and leaves default isolation alone.
- A target's setting does not reach a sibling target or a dependency.
- A misspelled upcoming feature is accepted without an error or a warning.
- Setting `swiftSettings` on a binary target makes the manifest invalid, and a loop over regular and test targets misses executables. The loop in the convention names the target types it applies to.
- The convention's example compiles with either default isolation, with and without Approachable Concurrency.

## Sources

- [SE-0466](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0466-control-default-actor-isolation.md) added the setting, and the [approachable concurrency vision](https://github.com/swiftlang/swift-evolution/blob/main/visions/approachable-concurrency.md) suggests it for apps, with libraries staying nonisolated. It allows a main-actor default for UI libraries and packages that organize an app.
- [SE-0461](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0461-async-function-isolation.md) defines `@concurrent` and `nonisolated(nonsending)`, and expects `@concurrent` to be used sparingly.
- Matt Massicotte, who first supported the main-actor default, argues against it in [MainActor by Default](https://massicotte.org/blog/mainactor-by-default/) and a [forum discussion](https://forums.swift.org/t/contemplating-default-isolation-control/88205). [Non-Sendable First Design](https://massicotte.org/blog/non-sendable-first-design/) is the source for leaving types plain unless they need isolation. The forum discussion is small and self-selected.

## Still To Come In Swift

- [SE-0540](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0540-default-target-settings.md) adds package-wide default settings in Swift 6.5, which will replace the loop.
- [SE-0478](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0478-default-isolation-typealias.md) adds a per-file default. It is accepted, and Swift 6.4.4 does not support it.

## Open

- Existing projects have not been moved. That work belongs in each project.
- No shared decision record exists for this convention. It needs Sam's separate confirmation.

Swift plugin 0.13.0.
