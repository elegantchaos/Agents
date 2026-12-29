# WT1: Fresh-Session Worktree Acceptance

- **Status:** Planned
- **Depends on:** nothing
- **Sources:** [Worktree preparation](../journal/2026-10-29-worktree-preparation.md), [Worktree attachment](../journal/2026-11-16-worktree-attachment.md), [Agents #38](https://github.com/elegantchaos/Agents/pull/38), [Agents #47](https://github.com/elegantchaos/Agents/pull/47), [review of PR 77](../reviews/PR-77.md)

## Finish Condition

Run the Git skill's workflow in fresh sessions against Bookish, with no existing worktree for the task. Cover both creation at the intended path and creation elsewhere. Each run satisfies the following conditions:

- The session fetches before creating the worktree. A clean, unused local default branch that was behind ends at `origin/<default-branch>` with a clean status, submodules included. A dirty one is left alone and reported.
- Git lists the prepared checkout at the absolute path printed by `agt worktree path`. The final path printed by `agt worktree prepare` matches it.
- If the checkout started elsewhere, preparation moves it before initialising submodules. Git lists the checkout only at the final path, and the original checkout path is gone.
- Submodules are initialised at the final path. Running `agt validate --target <target>` there executes tests and passes. Record the target and result.
- If the runtime supports worktree attachments, the session is attached at the final path. If the checkout moved, any attachment at its former path has been removed.

Record the initial and final checkout paths and the results in the journal. Correct the Git skill if its instructions fail to produce these outcomes.

## Notes

Run these checks after installing the updated AgentTools commands and shared guidance.
