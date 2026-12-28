# SG2: AgentTools 4.9 Guidance

- **Depends on** [AgentTools 4.9](https://github.com/elegantchaos/AgentTools/releases/tag/v4.9.0)
- **Sources** [Workflow linting](https://github.com/elegantchaos/AgentTools/pull/40), [recorded passes](https://github.com/elegantchaos/AgentTools/pull/37) and [paired preparation](https://github.com/elegantchaos/AgentTools/pull/38)

## Finish Condition

Worktree setup fetches first and safely fast-forwards clean main checkouts. Workflow changes get one strict lint check. Agents can distinguish fresh execution, reused steps and earlier results assessed against a diff.

## Outcome

[PR #77](https://github.com/elegantchaos/Agents/pull/77) updates both skills. The [journal](../../journal/2026-12-28-agt-49.md) links the updated Git and Swift guidance.
