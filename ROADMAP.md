# Shared Agents Roadmap

Where the shared agent guidance is going: what it is for, what is in flight, what comes next and what is delivered. Each piece of open work has a [work item](extras/work/README.md), which owns its detail; history is in the [journal](extras/journal/index.md) and binding choices are in the [decision log](extras/decisions/).

This repository owns guidance and capabilities shared across projects. It has no release schedule or finished end state. Other projects appear only where their work provides evidence or a dependency for shared guidance; their own plans belong in their own roadmaps.

Sam curates priorities. A proposed item stays proposed until Sam confirms it, and newly captured ideas do not become commitments automatically.

## Aims

- Consistent, useful guidance across supported agent runtimes, maintained at one canonical source and installed through the refresh workflow.
- Reliable implementation and reviews: clear ownership, meaningful validation, precise evidence and explicit gaps, without needless ceremony.
- Continuity between chats and projects: quickly recover the current focus, parked work, dependencies and the concrete next step.
- Shared guidance for the tools Sam uses to capture and organise work, where those tools support agent access.

## Now

| Item | Status |
| --- | --- |
| [RP1: Roadmap And Work Items Trial](extras/work/RP1%20Roadmap%20And%20Work%20Items%20Trial.md) | Started |
| [WT1: Fresh-Session Worktree Acceptance](extras/work/WT1%20Fresh-Session%20Worktree%20Acceptance.md) | Planned |

RP1 runs alongside other work and collects evidence as the pattern is used. Return to WT1 and start a fresh session against the Bookish fixture.

## Next

In rough order of need.

| Item | Status |
| --- | --- |
| [RQ1: Review Quality Evaluation](extras/work/RQ1%20Review%20Quality%20Evaluation.md) | Planned |
| [CC1: Claude Code Allow Rules](extras/work/CC1%20Claude%20Code%20Allow%20Rules.md) | Proposed |
| [TR1: SwiftUI Trace Command](extras/work/TR1%20SwiftUI%20Trace%20Command.md) | Proposed |
| [WT2: Default Branch Update Command](extras/work/WT2%20Default%20Branch%20Update%20Command.md) | Proposed |

## Later

Ideas without an item. Check each one's current status before creating an item for it.

- **Stack access guidance:** parked at Sam's request. When Stack agent access is scheduled, assess whether reusable guidance is needed here; the access itself belongs in Stack.
- **Environment bootstrap:** settle ownership and ordering across Homebrew, Mint, asdf, Python and homebrew-xpkg before automating more setup. Deferred in the [8 October journal](extras/journal/2026-10-08.md).
- **SwiftUI diagnostic helpers:** a runtime-selectable view-change logging helper, explored in the same journal. Check whether its proposed external package exists and is useful first.

## Parked

| Item | Status |
| --- | --- |
| [SW1: Swift Simplification Guidance](extras/work/SW1%20Swift%20Simplification%20Guidance.md) | Parked |

## Delivered

What the shared guidance provides now. The journal holds the detail and evidence.

- **Local inference and evaluation:** the [operating guide](extras/documentation/Local%20Inference.md) records the restricted-account Ollama service. The [evaluation procedure](extras/documentation/Coding%20Harness%20Evaluation.md) provides a qualified Swift fixture and fixed prompts for Claude Code and Codex, records run-specific results, and describes isolated local runs and independent grading. Desktop local routing remains unestablished. See [LI1](extras/work/Done/LI1%20Local%20Inference%20And%20Evaluation.md).
- **Distribution:** the `baseline` plugin and one plugin each for Swift, JavaScript, Python and Ruby, with `agt refresh` installing them in Claude Code and Codex with shared sandbox and rule configuration. See [LP1](extras/work/Done/LP1%20Language%20Skills%20As%20Plugins.md) and decisions [0002](extras/decisions/0002-language-skills-and-plugins.md) and [0003](extras/decisions/0003-runtime-installation.md).
- **Shared baseline:** `COMMON.md`, required by each adopting project's `AGENTS.md`, with task-specific guidance in skills. See [decision 0005](extras/decisions/0005-shared-baseline.md).
- **Shared guidance from project feedback:** the baseline and Swift skills cover when validation results carry forward, how to offer Git and release actions, when a decision earns a record, and how to handle testing, localisation and diagnostics. See [SG1](extras/work/Done/SG1%20Shared%20Guidance%20From%20Project%20Feedback.md).
- **Reviews:** decision coverage, complete skill reading and checklist checks before finishing a review or giving a verdict, action-first reporting and change-driven codebase-effect investigation. Correctness findings explain the trigger and impact, and optional second-pass findings are verified before they are reported as confirmed. Reports are saved in the project's reviews directory and pushed to the branch reviewed so another agent can act on them. Each report serves the user first and the agent that makes the fixes second, and a focused check answers a question about one topic in chat. See [Review evidence and coverage](extras/journal/2026-11-23-review-evidence-and-coverage.md) and [Review report handoff](extras/journal/2026-11-19-review-report-handoff.md).
- **Records:** design confirmation gates, decision records revised in place, journal and index rules, and permalinks for historical links, repaired by `agt links --fix-history`. See [Decision revision policy](extras/journal/2026-11-11-decision-revision-policy.md) and [Historical links](extras/journal/2026-11-16-historical-links.md).
- **Worktrees and validation:** `agt worktree path` and `agt worktree prepare` for setup, Codex attachment at the final checkout path, and `agt validate` with targeted, change-scoped and full modes. Agents fetch before creating each worktree and bring a clean, unused default branch up to date, with its submodules. In this repository they then run `agt refresh`. `agt format --check` covers workflow linting. The Swift validation skill explains how validation chooses its baseline, when to reuse recorded passes and how to report them. See [SG2](extras/work/Done/SG2%20AgentTools%204.9%20Guidance.md). Fresh-session acceptance is WT1. See [Worktree preparation](extras/journal/2026-10-29-worktree-preparation.md) and [Validation modes](extras/journal/2026-11-09-validation-modes.md).
- **Calendar and session tools:** guidance merged in Agents #40.
- **Localisation:** generated string catalog symbols by default, text parameters and storage chosen by what callers pass and what the type does with the text, and the `defaultLocalization` that SwiftPM symbol generation needs. See [Generated localisation symbols](extras/journal/2026-11-18-generated-localisation-symbols.md).
- **Swift organisation and async tests:** declaration reordering preserves affected contracts, synthesized conformances stay where the compiler can synthesize them, and Swift Testing owns suite serialization and explicit readiness and completion checks. See the [Hughes skill comparison](extras/journal/2026-11-09-hughes-skill-comparison.md).
- **Design before coding:** `baseline:standards` asks what already owns a responsibility, what a change makes obsolete and what it could simplify before work starts. The Swift language, SwiftUI, concurrency, SwiftData and testing skills each name their required references and have a checklist. See [Skill review fixes](extras/journal/2026-12-25-skill-review-fixes.md).
- **Explicit isolation:** `swift:concurrency` sets one group of concurrency settings for every Swift target, with Swift 6.4 as the minimum, and says when to write `@MainActor`, `nonisolated` and `@concurrent`. See [decision 0006](extras/decisions/0006-explicit-swift-isolation.md) and [Explicit isolation convention](extras/journal/2026-12-26-explicit-isolation-convention.md).
- **One rule where skills disagreed:** old idioms are converted wherever they are found, released data is preserved, builds go through `agt` where it supports them, and lint findings and Swift warnings are always fixed. See [GC1](extras/work/Done/GC1%20Guidance%20Contradictions.md) and [Guidance contradictions](extras/journal/2026-12-26-guidance-contradictions.md).
- **Async and failure rules:** superseded work checks that it is still current before publishing, progress is never recorded ahead of the work it covers, and loading views always end in a visible state. See [Async and failure rules](extras/journal/2026-12-26-async-and-failure-rules.md).
- **Looking beyond one project:** `baseline:standards` says where to look for code another project already has and how to judge duplication. Diff and full reviews check shared packages and judge changed API from its callers' side, and a cross-project review compares several projects on request. See [Cross-project review](extras/journal/2026-12-26-cross-project-review.md).

## Keeping This Current

- Change Now, Next and Later when an item is created, started, parked or finished, in the same PR as that work. The [work item lifecycle](extras/work/README.md#lifecycle) says what else changes.
- Change Delivered when finished work changes what the shared guidance provides.
- Keep one return point in Now, naming the concrete next step.
