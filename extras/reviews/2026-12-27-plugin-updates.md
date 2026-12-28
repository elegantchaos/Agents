# Baseline 0.11.0 and Swift 0.15.1 Review

Diff review of the combined plugin updates in PRs #68–73 at f79138a4f6e756f5a368c60f0be7d6bf13f2656a on 27 December 2026.

## Summary

**Ready after fixes.** Keep the new rules for reviewing callers, preserving released data and making Swift isolation explicit. Both runtimes have the intended files. The new cache example prevents a stale write but leaves the download running. The guidance now sends more work through task groups, where an older explanation promises cancellation that Swift does not provide. Three older snippets also fail the current compiler checks.

## Actions

| ID | Severity | Problem | Action |
| --- | --- | --- | --- |
| F1 | Should fix | Clearing a cache leaves downloads running | Cancel before dropping handles |
| F2 | Should fix | Child failure is mistaken for group cancellation | Distinguish catching from propagating |
| F3 | Should fix | Two injected fetch methods cannot update their struct | Restore mutating |
| F4 | Should fix | The request example fails warnings-as-errors | Use a constant |
| F5 | Should fix | Reviewers get conflicting Sendable rules | Apply one eligibility test |
| F6 | Should fix | Installation notes promise live source edits | Document refresh for both runtimes |

## Findings

Swift skill paths below are relative to `plugins/swift/skills/`.

### F1 · Clearing a cache leaves downloads running

**Should fix.** Start a download, wait until it suspends, then call `clear()`. Another request for the same URL can now start a second download while the first continues.

- **Where** — `concurrency/references/actors.md:32–56`, VideoCache.clear, and `concurrency/references/bug-patterns.md:24`, the shorter fix.
- **Cause** — Removing the dictionary entries invalidates the identity check but sends no cancellation request. Running the published actor with a gated download returned false for Task.isCancelled after clear and zero cached entries. The stale-write guard works.
- **Rule** — `concurrency/references/bug-patterns.md:86` requires cancellation and invalidation on clear. See also `concurrency/SKILL.md:67–68`.
- **Fix** — Cancel each task in inFlight.values before emptying the dictionary. Retain the identity check for downloads that ignore cancellation. If an existing waiter must receive the result even after clear, state that separate lifetime and distinguish eviction from stopping work.
- **Done when** — A suspended download observes cancellation on clear, two concurrent misses still share one download, and a late completion cannot evict a replacement or refill an empty cache.

### F2 · A throwing child need not cancel its siblings

**Should fix.** Code following the loop rule can hang waiting for a sibling that expects cancellation after another child throws.

- **Where** — `concurrency/references/structured.md:75`, Error handling with partial results. The statement predates this update. Lines 10–26 now direct loop users here.
- **Cause** — With one child suspended and the other throwing, catching the error from group.next() inside the group left both group.isCancelled and the suspended child's Task.isCancelled false. I released the sibling explicitly.
- **Fix** — Explain that propagating the error out of the ordinary throwing group's body cancels remaining children. If handling it inside, call cancelAll() when the remaining work should stop. Keep the partial-results example. See the [Swift standard library](https://github.com/swiftlang/swift/blob/main/stdlib/public/Concurrency/TaskGroup.swift#L132-L158).
- **Done when** — Contrast catching inside the group with letting the same error escape. A cooperative sibling sees cancellation only in the latter case absent another cancellation request.

### F3 · Both injection examples lose mutating

**Should fix.** In `testing/references/writing-better-tests.md:54–61,68–71,89–92`, both replacements for News.fetch assign to stories on immutable self. Restore `mutating` on both. Each failed independently inside the supplied struct and passed with that one change.

### F4 · The cancellation example fails the warning policy

**Should fix.** In `concurrency/references/cancellation.md:37–47`, fetchImage declares a request it never mutates. Change var to let. Swift 6.4.4 rejected the original with VariableNeverMutated under warnings-as-errors and accepted the change.

### F5 · Reviewers get conflicting Sendable rules

**Should fix.** An actor-protected reference without a lock is explicitly allowed by `concurrency/references/bridging.md:43–44` and ruled out by `concurrency/SKILL.md:53`. The new checklist at line 73 also accepts immutability as evidence. See `concurrency/references/actors.md:69`, `hotspots.md:32` and `diagnostics.md:15` in that references directory.

- **Fix** — Keep the narrower core rule for unchecked Sendable and refer to it from each review check. Give nonisolated(unsafe) its own test. Verify the same outcome for a lock-backed class, a merely asserted actor convention and an immutable class eligible for checked conformance, whichever reference is read first.

## Codebase Effect

### Made Obsolete

**No further removals recommended.**

### Simplification Now Possible

**No further simplifications recommended.**

### Duplication

**No additional duplication found.**

### Design Clarity

**Recommended actions** — F6. Correct `plugins/swift/README.md:19–26` and `plugins/baseline/skills/refresh/references/global-mode.md:16`. Both say Claude Code loads these plugins in place. This installation registers separate versioned cache directories for both plugins, with distinct files from the source. Starting a session alone is unreliable advice. Point both documents at the version bump and refresh instructions in the root README, lines 33 and 87. Verify the documented procedure against both registered paths after the next version bump.

## Not Checked

No reinstall or fresh Claude session. The comparison covers installed contents, not automatic selection or reviewer performance. No app run, trace analysis or exhaustive compilation of illustrative fragments. These are plugin guidance changes with no root Swift package or Xcode project. Worktree preparation initialised submodules and stopped at that project discovery step.

## Review Record

Compared the 35 changed plugin files against 610293d3d91b635524491e4c922fa05e119f5490. Checked all six decisions, the prior review outcomes, PR descriptions, journal, GC1, project instructions, marketplace entries and the guidance that selects and consumes these rules. The earlier PRs reported individual validation and Swift experiments. Their results predate the combined head.

Read all skills and references in baseline (standards, review, git, records, refresh, tools, summaries), Swift (language, concurrency, SwiftUI, SwiftUI trace, SwiftData, testing, validation) and Python. Checked the changed files against applicable checklists.

At the reviewed head both installed copies of each plugin matched source recursively. All 14 skill validations, both Claude plugin manifests, the Claude marketplace, the standalone skills audit, link checks and plugin diff whitespace passed. Used standalone Swift 6.4.4 probes in Swift 6 mode for F1–F4 because these Markdown snippets have no build target. The compiler fixes were tried only on standard input.

## Outcome

Settled on 28 December 2026, on the branch that holds this report. F1 to F5 are fixed and F6 is declined. The snippets were compiled and run as published, with Swift 6.4.4 in Swift 6 mode and warnings as errors. F1, F3 and F4 failed before the edits and pass after them.

- **F1:** `clear()` cancels each download before dropping it. A suspended download sees the cancellation, two concurrent misses share one download, and a late completion neither removes its replacement nor refills the cache. The text says what waiting callers receive, and what to do if they must still get the video.
- **F2:** the text contrasts an error that leaves the group's body with one caught inside it, and says when to call `cancelAll()`. A probe confirmed both cases. It also confirmed that `withThrowingDiscardingTaskGroup` cancels the other children as soon as one throws, which the text now says.
- **F3:** both replacements for `News.fetch` are `mutating`.
- **F4:** the request is a constant.
- **F5:** `@unchecked Sendable` is only for a type whose own internal lock guards all of its mutable state, and every reference that mentions it agrees. That includes a line in `diagnostics.md` that accepted being certain, which this report did not list. `nonisolated(unsafe)` has its own rule: only for state that never changes once it is set. A lock-backed class needs the unchecked conformance, an immutable class and one using `Mutex` compile with the checked one, and a class protected only by convention does not qualify.
- **F6:** declined, because the documents were right. Claude Code loads a relative-path plugin in place when its marketplace was added from a local folder, [as its documentation says](https://code.claude.com/docs/en/plugins/loading). The session that made these fixes loaded its skills from this repository's `plugins/` folder, although the registry named the cached copies. Both documents now say that Claude Code does not run those copies, since the registry is what misled this review.
