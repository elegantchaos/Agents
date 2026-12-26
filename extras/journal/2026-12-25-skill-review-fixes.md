# Skill Review Fixes

A review of every shared skill, its references, the decisions and the open work, followed by the fixes Sam approved. The review also read 79 past review reports from four projects and 21 Claude Code session transcripts on one Mac, and compiled doubtful Swift claims with Swift 6.4.4.

## Corrected Guidance

- **Where `nonisolated` async functions run.** The concurrency skill said they stay on the caller's actor from Swift 6.2. They do so only with the `NonisolatedNonsendingByDefault` upcoming feature. A test program in Swift 6 mode ran a plain `nonisolated` async function off the main actor by default and on it with the feature enabled. `nonisolated(nonsending)` and `@concurrent` behaved the same under both settings, so the skill recommends them where the location matters.
- **Cancelling a stored task in `deinit`.** The recommended example captured `self` strongly, so `deinit` could not run while the work did. `[weak self]` with `await self?.fetchData()` failed in the same way, because the running call holds `self`. The new example captures the service and uses `self` only to publish; the object was released and the work was cancelled.
- **`ForEach` over `enumerated()`** compiles directly only for iOS 26 and macOS 26 targets or later. Earlier targets need an array.
- **The SwiftData store example** had no initializer and did not compile.
- **Old skill names** `swiftui-pro` and `swift-concurrency-pro` are replaced by the plugin names.

## Skill Loading

In the transcripts, skills that mark required references had them read in most sessions: 8 of 8 for `swift:language` and 14 of 15 for `swift:validation`. `swift:concurrency` marked none, and 3 of 6 sessions that loaded it read any. The sample covers one runtime on one machine.

`swift:concurrency`, `swift:swiftdata` and `swift:testing` now use the Required References and Further References form of the language and SwiftUI skills. Each has a checklist drawn from its existing rules. The JavaScript, Python and Ruby skills get the same change in their own repositories: [javascript-skill #1](https://github.com/elegantchaos/javascript-skill/pull/1), [python-skill #1](https://github.com/elegantchaos/python-skill/pull/1) and [ruby-skill #1](https://github.com/elegantchaos/ruby-skill/pull/1). Their submodule revisions here move once those merge.

## Design Before Coding

`baseline:review` asks what a change makes obsolete, what it could simplify and what it duplicates. Those questions came up only after the code existed. `baseline:standards` now asks a short version before coding starts and has a checklist item for it.

## Held And Proposed

Sam held back every contradiction between skills to go through one at a time. They are in [GC1](https://github.com/elegantchaos/Agents/blob/182ea6dae23e0a4a04e3030a65397dae867ee7e3/extras/work/GC1%20Guidance%20Contradictions.md).

Rules for stale async results, partial failure, and loading and failure states are drafted in a separate PR for Sam to approve. About ten of the 45 or so most recent reports contain a finding of each of the first two kinds, judged from finding titles.

## Setup On The Reviewed Mac

The retired `codex-git` checkout and its links were still in place, and sessions were still loading it. The checkout matched its published `main` and had no local work, so it was removed. The personal files that load `VOICE.md` were missing or empty and were copied from Sam's other Mac. The shared Python environment was missing and was rebuilt with the README's steps on Python 3.14.8t.

## Validation

`quick_validate` passes for all 14 plugin skills and the three language skills. `claude plugin validate` passes for both plugins and the marketplace, `agt links` reports no broken links, and `agt skills audit --all` passes. The corrected Swift examples compile in Swift 6 mode. Whether these changes improve agents' work has not been measured.

Baseline plugin 0.8.45, Swift plugin 0.12.7.
