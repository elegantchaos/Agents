# Isolation conventions

If it matters where code runs, the source says so. A reader should be able to tell from the declaration, without looking up the target's build settings.

## Settings

Every target uses the same settings, test targets included:

- **Swift 6.4 or later.** Packages declare `// swift-tools-version: 6.4`.
- **Default isolation left unset,** so that unmarked code is `nonisolated`, as it is in the language. Do not add `.defaultIsolation(MainActor.self)` or set `SWIFT_DEFAULT_ACTOR_ISOLATION` to `MainActor`. New Xcode app projects set it; remove it.
- **Approachable Concurrency on.** It makes unmarked `async` functions run on their caller's actor and infers isolated conformances. It does not change default isolation.

For Xcode targets, set `SWIFT_APPROACHABLE_CONCURRENCY = YES` once in the project's configuration. Packages ignore that setting, and one target's settings do not reach other targets or packages, so add this after each package declaration:

```swift
for target in package.targets where [.regular, .executable, .test, .macro].contains(target.type) {
  target.swiftSettings = [
    .enableUpcomingFeature("ApproachableConcurrency"),
    .treatAllWarnings(as: .error),
  ] + (target.swiftSettings ?? [])
}
```

Keep the shared settings first, so that a target's own settings can override them. The second setting is not about concurrency. It is here so that one loop holds every shared setting; `swift:language` explains it in its `references/toolchain.md`.

`ApproachableConcurrency` includes `NonisolatedNonsendingByDefault` and `InferIsolatedConformances`; do not list them as well. The compiler ignores feature names it does not recognize, so a misspelled name builds cleanly and has no effect.

## What to write

- **`@MainActor`** on UI state, including `@Observable` models, and on anything else that must run on the main actor. Isolation that comes from the type's own declaration, such as `struct BookList: View`, does not need repeating. A conformance added in an extension does not isolate the rest of the type. Never conform to `View` in an extension. For other `@MainActor` protocols, mark the type or the members that need it. See the inference rules in `actors.md`.
- **Nothing** on other types. Isolation is a constraint, so add it only for a reason. Make values that cross actors `Sendable`. A mutable class used from one place can stay a plain non-`Sendable` class, because the compiler keeps it with the actor that owns it.
- **`nonisolated`** on its own only to opt out of isolation that would otherwise apply, such as on a member of a `@MainActor` type or an actor. It adds nothing to an ordinary type or function.
- **`@concurrent`** on `async` functions whose work must leave the caller's actor.
- **`nonisolated(nonsending)`** on an `async` function that must stay on its caller's actor. An unmarked function stays there only because of the target's settings, so mark it when staying matters. Most functions work wherever they run and need no mark.

An unmarked `async` function says that it does not matter where it runs. One that does heavy synchronous work is a defect, whatever the settings.

```swift
struct BookImporter: Sendable {
    /// Decodes off the caller's actor, because a large library takes long enough to block the interface.
    @concurrent
    func decodeBooks(from data: Data) async throws -> [Book] {
        try JSONDecoder().decode([Book].self, from: data)
    }
}

@Observable
@MainActor
final class LibraryModel {
    private(set) var books: [Book] = []
    private let importer = BookImporter()

    func load(_ data: Data) async throws {
        books = try await importer.decodeBooks(from: data)
    }

    nonisolated static func sortKey(for title: String) -> String {
        title.lowercased()
    }
}
```

## Using `@concurrent`

- Use it for CPU-heavy work such as parsing, image processing, compression, or large transforms.
- Do not use it for ordinary async I/O, which already suspends without blocking the caller's actor.
- Put it on the smallest function that does the heavy work. Values passed in and out cross actors, so they face stricter checks.
- It implies `nonisolated`, including inside a `@MainActor` type. Do not write both.
- It applies only to `async` functions. To move synchronous work, call it from a `@concurrent` function.

## Where an unmarked `async` function runs

An unmarked `async` function in a `nonisolated` context depends on the settings, which matters when reading code that does not follow these conventions:

- **By default, including in Swift 6 language mode,** it leaves the caller's actor and runs on the concurrent pool.
- **With Approachable Concurrency, or `NonisolatedNonsendingByDefault` alone,** it stays on the caller's actor. Called from the main actor, it runs on the main actor.

`nonisolated(nonsending)` and `@concurrent` behave the same under either setting. The compiler reports neither a change of location nor heavy work left on the main actor when the values involved are `Sendable`.

## Projects with other settings

- Check each target's settings before reasoning about where its code runs. Neighboring modules can differ, and code moved between them can change where it runs without any source change.
- In a target that defaults to the main actor, unmarked code behaves as if it were `@MainActor`. Imported modules keep their own defaults, so calling `URLSession` from main-actor code does not move networking onto the main actor.
- Write the annotations above in code you add or change, whatever the settings. In a main-actor default target, a type that should not be on the main actor also needs `nonisolated`.
- Propose moving a project to these settings as its own change, and do not include it in other work.

To move a target off a main-actor default:

1. Raise it to Swift 6.4 and apply the settings above. Remove the experimental `SendableProhibitsMainActorInference` feature, which only matters with a main-actor default.
2. Build the targets in dependency order. Most errors are UI state that needs `@MainActor`, plain values that need `Sendable`, or static variables that should be constants.
3. Look for UI-facing `@Observable` classes and other UI state without `@MainActor`. The compiler does not find all of them.
4. Look for `async` functions that do heavy work and mark them `@concurrent`. The compiler does not find these.
5. Delete each `nonisolated` that no longer opts out of anything.
