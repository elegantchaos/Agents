# GC1: Guidance Contradictions

- **Status:** Planned
- **Depends on:** Sam's decision on each item
- **Sources:** [Skill review fixes](../journal/2026-12-25-skill-review-fixes.md)

## Finish Condition

Sam has chosen a rule for each contradiction below, the owning skill states it once, and the other places agree with it or point to it.

## Notes

The December skill review found these. Sam held them back from the fixes that followed, to go through one at a time.

1. **Grand Central Dispatch.** [language.md](../../plugins/swift/skills/language/references/language.md) and the `swift:language` checklist ban it. `swift:concurrency` accepts it in low-level code, framework interop and performance-critical synchronous work, and says not to flag it.
2. **Modernising old code.** [implementation.md](../../plugins/baseline/skills/standards/references/implementation.md) says to modernise aggressively, and the Swift plugin's [review plan](../../plugins/swift/REVIEW.md) says to migrate XCTest during relevant work. The [XCTest](../../plugins/swift/skills/testing/references/migrating-from-xctest.md) and [completion-handler](../../plugins/swift/skills/concurrency/references/interop.md) references say to leave existing code alone unless asked.
3. **SwiftData migrations.** [core-rules.md](../../plugins/swift/skills/swiftdata/references/core-rules.md) recommends a migration schema nearly always. `implementation.md` says not to add migrations unless the project requires data preservation.
4. **Building Xcode projects.** [toolchain.md](../../plugins/swift/skills/language/references/toolchain.md) prefers the Xcode MCP's `BuildProject`. `swift:validation` requires `agt validate`.
5. **Review report format.** `swift:concurrency`, `swift:testing` and `swift:swiftdata` each define an output format for reviews. `baseline:review` defines its own.
6. **Reading every skill for a review.** `baseline:review` requires every applicable skill and all its references. `refresh`, `summaries` and `tools` add about 6,100 words and rarely bear on a code change. Sam set the rule deliberately, so this asks whether to keep it as it is.
