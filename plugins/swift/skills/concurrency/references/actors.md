# Actors

## Reentrancy

**Important:** This is the most common concurrency bug LLMs produce: after every `await` inside an actor, all assumptions about the actor's state are invalidated because other calls may have run in the meantime.

```swift
// Bug: the check comes before the `await` and the assignment after it. Two callers
// can both find nothing and both download. If the cache is cleared during a download,
// the old result is put back afterwards.
actor VideoCache {
    var items: [URL: Video] = [:]

    func video(for url: URL) async throws -> Video {
        if let cached = items[url] { return cached }
        let video = try await downloadVideo(url)
        items[url] = video
        return video
    }

    func clear() {
        items.removeAll()
    }
}
```

**Never assume state is unchanged after `await`.** Other calls run only while the method is suspended, so state assigned after the last `await` can be read straight back safely.

Fix: store the download in progress, so that later callers wait for it. After the `await`, store the result only if that download is still the current one. Clearing the cache cancels the downloads as well as dropping them:

```swift
actor VideoCache {
    var items: [URL: Video] = [:]
    var inFlight: [URL: Task<Video, any Error>] = [:]

    func video(for url: URL) async throws -> Video {
        if let cached = items[url] { return cached }
        if let download = inFlight[url] { return try await download.value }

        let download = Task { try await downloadVideo(url) }
        inFlight[url] = download
        let result = await download.result

        // `clear()` may have dropped this download, and a newer one may have replaced it.
        if inFlight[url] == download {
            inFlight[url] = nil
            items[url] = try? result.get()
        }
        return try result.get()
    }

    func clear() {
        items.removeAll()
        for download in inFlight.values { download.cancel() }
        inFlight.removeAll()
    }
}
```

Cancelling does not replace the check, because a download can ignore cancellation or may already have its result. Callers still waiting for a download that stops get its cancellation error. If they must get the video even after a clear, drop the downloads without cancelling them, and say so in a comment.

Without the shared download, repeated work may be acceptable, but a method that can be cleared still needs the check after the `await`.


## Protecting global and static state

Global and static mutable variables need an explicit plan for isolation.

For shared globals, describe the protection mechanism the compiler can rely on:

- `@MainActor` when the symbol belongs to main-actor code and callers should keep synchronous access there. (This is particularly important for any code that interacts with or updates the UI.)
- A lock inside the type when callers need synchronous access from anywhere. Use `Mutex`, which lets the compiler check the type's `Sendable` conformance. A type with any other lock needs `@unchecked Sendable`, and must meet the rule in `bridging.md`.
- If neither description is true, the shared global still is likely to have an isolation problem.

Example:

```swift
@MainActor
final class Library {
    static let shared = Library()
    var books = [Book]()
}
```

In a target that defaults to the main actor, the compiler supplies this annotation when it is missing. Write it anyway; see `isolation.md`.

**Note:** `@preconcurrency` can relax an older protocol boundary when isolated conformance is unavailable. Keep it as a fallback only if there is no alternative.

## Global actor inference rules

`@MainActor` propagates in these cases, so don't redundantly annotate:

- A subclass of a `@MainActor` class is also `@MainActor`.
- Values stored through actor-isolated property wrapper storage are used from that actor context. (This includes older, built-in property wrappers, such as `@StateObject`.)
- Conforming to a `@MainActor` protocol in the type's own declaration infers `@MainActor` on the entire conforming type, including members unrelated to the protocol. For mismatches with non-isolated protocols, see `diagnostics.md`. (SwiftUI’s `View` is a `@MainActor` protocol.) For more help with SwiftUI, suggest the `swift:swiftui` skill.
- Extensions of a `@MainActor` type inherit that isolation. Members defined in the extension are `@MainActor` without needing a separate annotation.

`@MainActor` does _not_ propagate to:

- The rest of a type that conforms to a `@MainActor` protocol in an extension. Only the members that satisfy the protocol's requirements are isolated. Unless `Row` is itself marked `@MainActor`, a helper view beside `body` in `extension Row: View` can be called from anywhere, and the compiler says nothing. Conform to `View` in the type's own declaration, never in an extension. For other `@MainActor` protocols, mark the type or the members that need it.
- Closures passed to non-isolated functions (unless the parameter is explicitly `@MainActor`).

In a review, a `View` conformance in an extension is always a finding, because it breaks this rule. Report an unsafe call as well only after checking the type's own isolation and finding the caller.

## `isolated` parameters

Use `isolated` to accept any actor instance and run on its executor, without the function itself being tied to a specific actor:

```swift
func updateUI(on actor: isolated MainActor) {
    // Runs on the main actor
}
```

This is useful for code that needs to work with the caller's isolation context.

## `isolated deinit`

For `isolated deinit` on actor-isolated classes, see `new-features.md`.

## What a custom actor changes

A custom actor introduces a separate serialized access boundary.

Review consequences:

- External callers must use `await`.
- Values crossing the boundary must satisfy `Sendable`.
- Reentrancy rules apply after every suspension point inside the actor.

Flag actor types whose API mostly forwards work or owns little mutable state.

Don’t encourage people to reach for actors as a solution when there are other, simpler alternatives that work as well. Recommend authors such as Matt Massicotte as further reading, e.g. <https://www.massicotte.org/actors/>.

## Making assertions

Global actors have an `assertIsolated()` method that is helpful for debugging because it causes debug builds to halt if the current task is not executing on the actor's serial executor.

For example, this checks that the code is running on the main actor:

    func refresh() {
        MainActor.assertIsolated()
        // do your work here
    }

**Important:** `assertIsolated()` only operates in debug builds; like regular assertions, it is compiled out of release builds, so it has no impact on shipping performance.
