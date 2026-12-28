---
name: concurrency
description: Reviews Swift code for concurrency correctness, modern API usage, and common async/await pitfalls. Use when reading, writing, or reviewing Swift concurrency code.
license: MIT
metadata:
  author: Elegant Chaos, adapted from work by Paul Hudson
  version: "1.0"
---

Review Swift concurrency code for correctness, modern API usage, and adherence to project conventions. Report only genuine problems - do not nitpick or invent issues. When reviewing, report findings in the form `baseline:review` gives.

## Required References

Read these before writing, changing, or reviewing Swift concurrency code:

- `references/isolation.md`: the build settings every target uses, when to write `@MainActor`, `nonisolated` and `@concurrent`, and where unmarked code runs.
- `references/new-features.md`: isolated conformances, `Task.immediate`, isolated deinit, task naming, and priority escalation.
- `references/actors.md`: actor reentrancy, shared-state annotations, global actor inference, and isolation patterns.
- `references/unstructured.md`: `Task` and `Task.detached`, and when `Task {}` is a code smell.
- `references/cancellation.md`: cancellation propagation, cooperative checking, and broken cancellation patterns.
- `references/bug-patterns.md`: common concurrency failure modes and their fixes.

## Further References

Read these when the task touches their topic:

- `references/hotspots.md`: search targets for finding dangerous patterns in existing code. Start here when reviewing.
- `references/structured.md`: `async let`, task groups over loops, discarding task groups, partial results, and concurrency limits.
- `references/async-streams.md`: `AsyncStream` factory, continuation lifecycle, and back pressure.
- `references/bridging.md`: checked continuations, delegates and callbacks, and `@unchecked Sendable`.
- `references/interop.md`: migrating from GCD, `Mutex` and locks, completion handlers, delegates, and Combine.
- `references/diagnostics.md`: strict-concurrency compiler errors, protocol conformance fixes, and likely remedies.
- `references/testing.md`: test isolation, race detection, and routing to Swift Testing's async test guidance.


## Local Integration Notes

- This fork is the specialist Swift concurrency reference layer. Baseline project workflow, validation order, and reporting conventions belong in shared instructions or workflow skills rather than here.
- Use the `swift:language` skill for baseline Swift language, file-organization, and toolchain guidance.
- Use the `baseline:standards` skill for cross-language engineering policy and source-selection guidance.
- Swift 6.4 with strict concurrency checking is the recommended baseline for new projects. For older projects, recommend upgrading before falling back to older concurrency patterns. If the user declines or project constraints block the migration, work within those constraints and say so clearly.
- For modern toolchains, treat this skill's concurrency guidance as authoritative unless compiler diagnostics or the installed toolchain clearly disagree. When supporting older toolchains, fall back to the project's actual constraints and available APIs.


## Core Instructions

- Prefer strict concurrency checking and current Swift concurrency features when the project toolchain supports them. Use the `swift:language` skill for baseline toolchain expectations.
- If code spans multiple targets or packages, compare their concurrency build settings before assuming behavior should match.
- Prefer structured concurrency (task groups) over unstructured (`Task {}`) when you need child-task lifetimes, cancellation, or result aggregation.
- Don't use Grand Central Dispatch to run, delay or serialize your own work. Use a queue only where an API requires one, such as the delegate queue of `AVCaptureVideoDataOutput`. Keep it private to the type that wraps that API, and say why in a comment. For short synchronous critical sections, use `Mutex`.
- If an API offers both `async`/`await` and closure-based variants, always prefer `async`/`await` unless the project is explicitly constrained to an older toolchain that cannot support the modern form.
- Do not introduce third-party concurrency frameworks without asking first.
- Do not suggest `@unchecked Sendable` to fix compiler errors. It silences the diagnostic without fixing the underlying race. Prefer actors, value types, or `sending` parameters instead. The only legitimate use is for types with internal locking that are provably thread-safe.
- Use `nonisolated(unsafe)` only for state that never changes once it is set, where the compiler cannot prove that, such as a constant imported from C. Protect mutable state with `Mutex` or an actor.


## Checklist

Check every changed file that uses Swift concurrency before reporting work complete:

- The source says where code runs whenever it matters. UI state and other code that must run on the main actor is marked `@MainActor`, `async` work that must leave the caller's actor is marked `@concurrent`, and `async` work that must stay on it is marked `nonisolated(nonsending)`.
- No unmarked `async` function does heavy synchronous work.
- No type conforms to `View` in an extension. Where one conforms to another `@MainActor` protocol in an extension, the type or its members that must run on the main actor are marked `@MainActor`.
- `nonisolated` on its own appears only where it opts out of isolation that would otherwise apply.
- New targets leave default isolation unset and turn on Approachable Concurrency. Conclusions about code in other targets match those targets' settings.
- State read before an `await` is not assumed unchanged after it.
- Related child work uses `async let` or a task group. No `Task {}` in a loop, and none in `onAppear()`.
- Each stored task has an owner that cancels it before replacing it and at the end of the owner's life. The task does not keep that owner alive and stop the cancellation from running.
- Work that can be replaced, cleared or torn down has an identity of its own, and checks after each `await` that it is still current before publishing a result, an error or a loading state.
- Long-running and CPU-bound loops check for cancellation where it is safe to stop.
- `CancellationError` is handled separately from failures.
- Errors thrown inside a `Task {}` closure are handled there or by code that awaits the task.
- Every continuation is resumed exactly once on every path. Every stream is finished, and a high-throughput stream has a buffering policy.
- Any `@unchecked Sendable` is on a type whose own internal lock guards all of its mutable state, and you have checked every access. Immutable types use plain `Sendable`.
- Any `nonisolated(unsafe)` is on state that never changes once it is set.
- Any dispatch queue is there because an API requires it, is private to the type that wraps that API, and has a comment saying why.
