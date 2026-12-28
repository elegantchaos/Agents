# Hotspots

Search targets for concurrency review. When any of these appear in code, inspect carefully using the referenced rules.

## `DispatchQueue`

Legitimate only where an API requires a queue. Check that the queue is private to the type that wraps that API and that a comment says why. Flag any other use, including `asyncAfter` delays, hops to the main queue, and groups or semaphores used to wait for work. See `interop.md` for the replacements.


## `Task.detached`

Rarely correct. Usually means the author wanted background execution but should have used `@concurrent` or a task group. Check whether shedding actor isolation and priority is truly intentional. See `unstructured.md`.


## `Task {}` inside a loop

Always a finding. Use a task group, or a type that owns one task. See `structured.md`.


## `withCheckedContinuation` / `withCheckedThrowingContinuation`

Audit every code path to ensure the continuation is resumed exactly once. Watch for early returns, thrown errors, and callbacks that might never fire. See `bridging.md`.


## `AsyncStream` (closure-based initializer)

Prefer the modern `AsyncStream.makeStream(of:)` factory. If using the closure form, verify the continuation is finished in all cleanup paths. See `async-streams.md`.


## `@unchecked Sendable`

Should be very rare. Check that the type guards all of its mutable state with its own internal lock. Nothing else qualifies, and an immutable type can use plain `Sendable`. If it was added just to silence a compiler error, the real fix is usually an actor or value type. Check whether Swift 6 region-based isolation makes it unnecessary. See `bridging.md`.


## `MainActor.run {}`

Often unnecessary. If the surrounding code is already `@MainActor` (explicitly or via default isolation), this is a no-op. If it's used to hop to the main actor from a background context, check whether the function should just be `@MainActor` instead.


## Actors

Check for reentrancy bugs: any method that reads state, awaits, then writes state is suspect. See `actors.md` and `bug-patterns.md`.


## Force unwraps after `await` inside actors

A `!` on actor state that was checked before an `await` is a prime target for a latent crash, because another caller may have set the value to `nil` during the suspension. A value assigned after the last `await` is safe to read. See `actors.md`.
