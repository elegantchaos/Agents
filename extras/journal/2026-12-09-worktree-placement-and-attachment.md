# Worktree Placement And Attachment

Codex requires worktree creation under its own directory. Tested creating both the AgentTools and shared Agents checkouts there, moving them into their respective repositories with plain Git before initialising submodules, then attaching the new paths and removing the stale attachments. The shared Agents repository declares submodules, so its move also exercised Git's handling of an uninitialised submodule checkout.

Updated the Git skill to look up the intended destination, let the runtime create the checkout, and delegate relocation and preparation to AgentTools. Runtime attachment uses the final path. Updated [WT1](../work/WT1%20Fresh-Session%20Worktree%20Acceptance.md) for fresh Claude Code and Codex acceptance runs once the commands and guidance are installed.
