# GC1: Guidance Contradictions

- **Depends on:** Sam's decision on each item
- **Sources:** [Skill review fixes](../../journal/2026-12-25-skill-review-fixes.md)

## Finish Condition

Sam has chosen a rule for each contradiction below, the owning skill states it once, and the other places agree with it or point to it.

## Notes

The December skill review found these. Sam held them back from the fixes that followed, to go through one at a time.

1. **Grand Central Dispatch.** Settled 2026-12-26: banned except where an API requires a queue. [swift:concurrency](../../../plugins/swift/skills/concurrency/SKILL.md) owns the rule.
2. **Modernising old code.** Settled 2026-12-26: our code is modernised wherever an old idiom is found, in a PR of its own first when it would make the requested change hard to review. [implementation.md](../../../plugins/baseline/skills/standards/references/implementation.md) owns the rule.
3. **SwiftData migrations.** Settled 2026-12-26: stored data is preserved once software is released, and migrations start only from released versions. A version counts as released once anyone other than us has it, betas included. During development it can be reset. [implementation.md](../../../plugins/baseline/skills/standards/references/implementation.md) owns the rule.
4. **Building Xcode projects.** Settled 2026-12-26: `agt` wherever it supports the job, then Xcode's MCP tools, then `xcodebuild`, or SwiftPM for projects that do not need Xcode. The `swift:validation` [workflow](../../../plugins/swift/skills/validation/references/workflow.md) owns the order.
5. **Review report format.** Settled 2026-12-26: `baseline:review` defines the only format, and its [report](../../../plugins/baseline/skills/review/SKILL.md) now serves both the user and the agents that make the fixes. The Swift skills' before and after examples, rule names and prioritised list moved into it.
6. **Reading every skill for a review.** Settled 2026-12-26: every applicable skill and reference stays compulsory, except `refresh`, `summaries` and `tools`, which [baseline:review](../../../plugins/baseline/skills/review/SKILL.md) exempts by name.
7. **Lint findings elsewhere.** Raised by the answer to item 2. Settled 2026-12-26: every lint finding is fixed, in any file, and `agt format --check` must pass. The `swift:validation` [workflow](../../../plugins/swift/skills/validation/references/workflow.md) owns the rule.
8. **Quick checks of one topic.** Raised by the answer to item 5. Settled 2026-12-26: [baseline:review](../../../plugins/baseline/skills/review/SKILL.md) has a focused check, which only the user can ask for. It answers in chat and saves no report by default.

## Outcome

Delivered in [Agents PR 71](https://github.com/elegantchaos/Agents/pull/71). Sam chose a rule for each of the eight items, the owning skill states it, and the other places agree with it or point to it. Sam also added a rule that Swift warnings are errors, which [toolchain.md](../../../plugins/swift/skills/language/references/toolchain.md) owns. The [journal entry](../../journal/2026-12-26-guidance-contradictions.md) has the evidence and what remains unverified.
