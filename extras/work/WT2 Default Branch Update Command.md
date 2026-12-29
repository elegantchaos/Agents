# WT2: Default Branch Update Command

- **Status:** Proposed
- **Depends on:** an AgentTools release with the command
- **Sources:** F11 in the [review of PR 77](../reviews/PR-77.md), [Decision 0004](../decisions/0004-agenttools-supporting-commands.md)

## Finish Condition

One `agt` command fetches and does everything Updating The Default Branch describes in the [Git skill](../../plugins/baseline/skills/git/SKILL.md#updating-the-default-branch), and reports what it did or why it left the checkout alone. The Git skill and the refresh workflow name that command in place of the written steps.

## Notes

The command itself is AgentTools work. `agt worktree create` is the closest existing command, but it starts from the current `HEAD` and does not fetch. Decide whether this extends it or stands alone, because agents also create worktrees through their runtime. The written steps are enough until then.
