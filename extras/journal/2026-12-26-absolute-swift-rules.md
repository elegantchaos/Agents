# Absolute Swift Rules

Sam prefers absolute rules to hedged ones. Fixing the [review of PR 68](../reviews/PR-68.md) and the [review of PR 70](../reviews/PR-70.md) had left two Swift rules with exceptions that they do not need, so both are now flat bans.

- **No `Task {}` in a loop.** The exception was for tasks that must outlive the loop. A type that starts and cancels its own task covers that case, so the loop creates objects and never tasks.
- **No `View` conformance in an extension.** Only the members that `View` requires are isolated there, which leaves helper views unprotected. The compiler reports nothing when one of those helpers is used off the main actor. The type's own declaration isolates everything, and the compiler then warns about misuse. That warning does not fail the build, even with warnings treated as errors, because SwiftUI marks `View` as `@preconcurrency`. Marking the type `@MainActor` itself makes it an error. Other `@MainActor` protocols can still be adopted in an extension, because a plain data type may need one without becoming main-actor code.

Sam looked at the other rules that the reviews had narrowed and kept them as merged: SwiftData inverses, parameterized tests, documented warning exceptions, build tool fallbacks and recording progress.

Swift plugin 0.15.1.
