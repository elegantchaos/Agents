# SG2: AgentTools 4.9 Guidance

- **Depends on:** AgentTools [4.9](https://github.com/elegantchaos/AgentTools/releases/tag/v4.9.0) and [4.10](https://github.com/elegantchaos/AgentTools/releases/tag/v4.10.0)
- **Sources:** [Workflow linting](https://github.com/elegantchaos/AgentTools/pull/40), [recorded passes](https://github.com/elegantchaos/AgentTools/pull/37), [paired preparation](https://github.com/elegantchaos/AgentTools/pull/38), [automatic baselines](https://github.com/elegantchaos/AgentTools/pull/43) and the [review of PR 77](../../reviews/PR-77.md)

## Finish Condition

Worktree setup fetches first and safely fast-forwards a clean checkout of the default branch, with its submodules. Workflow changes get one strict lint check. Agents know how validation chooses its baseline, and can distinguish fresh execution, reused steps and earlier results assessed against a diff.

## Outcome

[PR #77](https://github.com/elegantchaos/Agents/pull/77) updates both skills and the refresh workflow. [WT2](../WT2%20Default%20Branch%20Update%20Command.md) proposes moving the branch update into `agt`. The [journal](../../journal/2026-12-28-agt-49.md) links the updated Git and Swift guidance.
