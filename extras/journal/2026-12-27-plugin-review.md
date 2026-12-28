# Plugin Review

The [combined review](../reviews/2026-12-27-plugin-updates.md) of baseline 0.11.0 and Swift 0.15.1 at f79138a found two cancellation problems, three snippets that fail compiler checks, conflicting guidance on unchecked Sendable and stale installation instructions. Both runtimes had copies matching the source. The review left the plugins unchanged.

## Follow-Up

On 28 December the first five findings were fixed and the sixth declined; the [review's outcome](../reviews/2026-12-27-plugin-updates.md#outcome) has the evidence.

- Clearing the example cache now cancels its downloads.
- The task group guidance says that catching a child's error inside the group cancels nothing.
- Three snippets that failed to compile are corrected.
- `@unchecked Sendable` has one rule wherever it is mentioned: the type's own internal lock guards all of its mutable state. `nonisolated(unsafe)` is only for state that never changes once it is set.

The installation instructions were right. Claude Code runs these plugins from this repository's folder. It also records a versioned copy in its cache, and that record is what the review relied on. The documents now mention the copy, so that it does not mislead anyone again.

Baseline plugin 0.11.2 and swift plugin 0.15.2.
