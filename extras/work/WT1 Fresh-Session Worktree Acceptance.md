# WT1: Fresh-Session Worktree Acceptance

- **Status:** Planned
- **Depends on:** nothing
- **Sources:** [Worktree preparation](../journal/2026-10-29-worktree-preparation.md), [Worktree attachment](../journal/2026-11-16-worktree-attachment.md), [Agents #38](https://github.com/elegantchaos/Agents/pull/38), [Agents #47](https://github.com/elegantchaos/Agents/pull/47)

## Finish Condition

- In a fresh Claude Code session, the Git skill's worktree workflow creates and prepares a Bookish checkout at the path printed by `agt worktree path`. Targeted validation runs there.
- In a fresh Codex session, the workflow prepares a Bookish checkout and attaches the chat at the final path. If Codex initially creates it elsewhere, preparation moves it before initialising submodules. The chat retains the final attachment.
- The results are journalled, and the Git skill is corrected wherever either flow departs from it.

## Notes

Run these checks after the AgentTools commands and the updated guidance are installed. Use Bookish to exercise submodule initialisation in both runtimes.
