# Bug patterns

Real concurrency failure modes that LLMs produce frequently, with the preferred fix for each.

## Actor reentrancy: check-then-act across `await`

**Failure:** Actor method checks state, awaits, then acts on the stale check. Other callers may have mutated state during the suspension.

```swift
// BUG: Two callers can both see nil and both download. If another caller clears
// the cache during a download, the old data is put back afterwards.
actor Cache {
    var data: [String: Data] = [:]

    func load(_ key: String) async throws -> Data {
        if let cached = data[key] { return cached }
        let loaded = try await download(key)
        data[key] = loaded
        return loaded
    }
}
```

**Fix:** Store the in-flight `Task`, so that later callers wait for it. When the cache is cleared, cancel it and drop it. After the `await`, store the result only if that task is still the current one. See `actors.md` for the full pattern.


## Stale results after the work was superseded

**Failure:** A search, load, save or restore finishes after it was replaced or cleared, or after its owner was torn down, and overwrites newer state. Cancelling the old task does not prevent this. Cancellation is cooperative, so the callee may ignore it or may already have its result.

```swift
// BUG: a slow result for "a" can replace the results for "ab".
func search(_ query: String) {
    searchTask?.cancel()
    searchTask = Task { results = (try? await service.search(query)) ?? [] }
}
```

**Fix:** Give each operation an identity, stored with the state it updates. After every `await`, and before every write, check that the operation is still the current one.

```swift
@MainActor
@Observable
final class SearchModel {
    private(set) var results: [Book] = []
    private(set) var failure: String?
    private let service: SearchService
    private var searchTask: Task<Void, Never>?
    private var currentSearch: UUID?

    init(service: SearchService) {
        self.service = service
    }

    isolated deinit {
        searchTask?.cancel()
    }

    func search(_ query: String) {
        clear()
        let id = UUID()
        currentSearch = id
        searchTask = Task { [weak self, service] in
            do {
                let found = try await service.search(query)
                guard let self, currentSearch == id else { return }
                results = found
            } catch is CancellationError {
                // The search was stopped, so there is no failure to show.
            } catch {
                guard let self, currentSearch == id else { return }
                failure = error.localizedDescription
            }
        }
    }

    func clear() {
        searchTask?.cancel()
        currentSearch = nil
        results = []
        failure = nil
    }
}
```

- Everything that ends the operation, such as replacing, clearing, closing, signing out or teardown, both cancels it and resets the identity.
- Errors, loading flags and cleanup go through the same check as results.
- Check before writing to storage or calling another service, because a later check cannot undo that write.
- Give every operation an identity of its own, even when the state already has a key such as the selected item's ID. When the user selects A, then B, then A again, the first request for A still matches that ID, and its late result or error replaces the newer one.
- Cancel the task when its owner goes away. A weak `self` only stops the result from being published; the work itself carries on.
- `Task.isCancelled` is enough only when everything that supersedes the work cancels that same task, from the same actor that checks it.
- Test it: start A, start B, let B finish before A, and expect B's result. Then start A, clear, let A finish, and expect the cleared state. Then start A, B and A again, let the first A finish last, and expect the second A's result. Then release the owner during an operation, and expect the operation to be cancelled.


## Continuation resumed zero times

**Failure:** A `withCheckedThrowingContinuation` callback never fires (object deallocated, network timeout with no callback, early return before registering the handler, etc). The caller hangs forever.

**Fix:** Audit every code path to confirm the continuation is resumed. If the underlying API can silently drop the callback, add a timeout or restructure so the caller isn't left waiting. Always use `withCheckedThrowingContinuation` (not the unsafe variant) so that missed resumes are easier to diagnose.


## Continuation resumed twice

**Failure:** Two callbacks (e.g., a success handler and a cancellation handler) both resume the same continuation. `CheckedContinuation` traps at runtime; `UnsafeContinuation` causes undefined behavior.

**Fix:** Restructure the callback wiring so only one path can reach the continuation. If that isn't possible, guard with a `Bool` flag or use an `actor` to serialize access. Always default to `CheckedContinuation` so double resumes surface immediately during development and testing.


## Unstructured tasks in a loop

**Failure:** `for item in items { Task { await process(item) } }` creates fire-and-forget tasks with no cancellation propagation, no error collection, and no way to await completion.

**Fix:** Use `withTaskGroup` or `withThrowingTaskGroup`. When the work must outlive the loop, give each piece an object that owns its task. See `structured.md`.


## Swallowed errors in Task closures

**Failure:** `Task { try await riskyWork() }` – if `riskyWork` throws, the error is silently lost. The user sees nothing; the operation just doesn't happen.

**Fix:** Handle the error inside the closure – show an alert, log to a visible surface, or propagate via a `@State` error property.

```swift
Task {
    do {
        try await riskyWork()
    } catch {
        self.errorMessage = error.localizedDescription
    }
}
```


## Blocking the main actor with synchronous work

**Failure:** CPU-intensive work runs on `@MainActor` (or inside `Task {}` called from `@MainActor`), causing UI freezes. With Approachable Concurrency on, an unmarked `async` function called from the main actor does its work there too. See `isolation.md`.

**Fix:** Move the expensive work into an explicitly offloaded function using `@concurrent`, or use `Task.detached` as a last resort.


## Unbounded AsyncStream buffer

**Failure:** A high-throughput producer yields values faster than the consumer processes them. With the default `.unbounded` buffering policy, memory grows without limit.

**Fix:** Specify `.bufferingNewest(n)` or `.bufferingOldest(n)`. See `async-streams.md`.


## Ignoring `CancellationError` in catch blocks

**Failure:** A `catch` block retries or shows an error alert for `CancellationError`, which is a normal lifecycle event (e.g., user navigated away).

**Fix:** Check for cancellation before handling other errors:

```swift
do {
    try await loadData()
} catch is CancellationError {
    // Normal – view disappeared or task was cancelled. Do nothing.
} catch {
    self.errorMessage = error.localizedDescription
}
```


## `@unchecked Sendable` hiding real races

**Failure:** A class is marked `@unchecked Sendable` to suppress compiler errors, but its mutable `var` properties have no synchronization. The data race still exists at runtime.

**Fix:** Restructure to use value types, use an `actor`, or move state behind a lock. See `bridging.md`.
