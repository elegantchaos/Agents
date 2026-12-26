# GC1: Guidance Contradictions

- **Status:** Started
- **Depends on:** Sam's decision on each item
- **Sources:** [Skill review fixes](../journal/2026-12-25-skill-review-fixes.md)

## Finish Condition

Sam has chosen a rule for each contradiction below, the owning skill states it once, and the other places agree with it or point to it.

## Notes

The December skill review found these. Sam held them back from the fixes that followed, to go through one at a time.

1. **Grand Central Dispatch.** Settled 2026-12-26: banned except where an API requires a queue. [swift:concurrency](../../plugins/swift/skills/concurrency/SKILL.md) owns the rule.
2. **Modernising old code.** Settled 2026-12-26: our code is modernised wherever an old idiom is found, in a PR of its own first when it would make the requested change hard to review. [implementation.md](../../plugins/baseline/skills/standards/references/implementation.md) owns the rule.
3. **SwiftData migrations.** Settled 2026-12-26: stored data is preserved once software is released or other people use it, and migrations start only from released versions. During development it can be reset. [implementation.md](../../plugins/baseline/skills/standards/references/implementation.md) owns the rule.
4. **Building Xcode projects.** Settled 2026-12-26: `agt` wherever it supports the job, then Xcode's MCP tools, then `xcodebuild`, or SwiftPM for projects that do not need Xcode. The `swift:validation` [workflow](../../plugins/swift/skills/validation/references/workflow.md) owns the order.
5. **Review report format.** Settled 2026-12-26: `baseline:review` defines the only format, and its [report](../../plugins/baseline/skills/review/SKILL.md) now serves both the user and the agents that make the fixes. The Swift skills' before and after examples, rule names and prioritised list moved into it.
6. **Reading every skill for a review.** `baseline:review` requires every applicable skill and all its references. `refresh`, `summaries` and `tools` add about 6,100 words and rarely bear on a code change. Sam set the rule deliberately, so this asks whether to keep it as it is.
7. **Lint findings elsewhere.** Raised by the answer to item 2. The `swift:validation` [workflow](../../plugins/swift/skills/validation/references/workflow.md) says to report lint findings in files the work did not change, and not to fix them unless asked.
8. **Quick checks of one topic.** Raised by the answer to item 5. The Swift skills' own formats also suited a request to check one topic, such as the concurrency in one file. `baseline:review` has no mode for that, so such a request gets a full review.
