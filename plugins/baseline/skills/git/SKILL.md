---
name: git
description: Use when working with Git or GitHub, including local repository operations, pull requests, draft releases, review feedback, and GitHub Actions CI triage.
---

# Git and GitHub

Use this skill for local Git work across agent environments. The GitHub workflows
apply when the repository is hosted on GitHub or the task targets GitHub. Prefer
a suitable connector for structured repository, issue, and PR data; use local
Git and `gh` for operations it does not cover, including Actions logs.

## Git Commands and Permissions

- Prefer SSH remotes (`git@` or `ssh://`). Do not rewrite existing remotes automatically.
- Prefer the tool's working-directory parameter and plain `git <subcommand>` so
  command-prefix rules match predictably. Use `git -C` when the interface needs
  it; it does not bypass filesystem restrictions.
- Follow the current session's sandbox and approval policy. A Codex prefix allow
  rule can preauthorise execution outside the sandbox; it does not change the
  permissions of a process that remains sandboxed. Check the actual execution
  mode rather than inferring it from a command's success. Under workspace-write,
  `.git` and resolved worktree Git directories are protected; other permission
  profiles may differ. When the active policy protects Git metadata, use its
  supported approval path for commands that write there. Do not change sandbox
  configuration as part of ordinary Git work.
- Use the runtime's configured approval process, including automatic review when
  enabled. Do not ask for an extra human confirmation after that process has
  authorised the action unless an explicit policy requires one. An allow rule
  can bypass the approval request; auto mode does not make such rules irrelevant.
- Diagnose lock errors from the actual message: permission-denied or
  operation-not-permitted failures differ from a lock that already exists.
  Do not delete locks or repeat failing writes as a substitute for diagnosis.
- Run Git mutations serially when they share repository metadata, including
  linked worktrees. Read-only inspection normally needs no escalation.
- This guidance grants no extra permission to unrelated commands.

## Branch Scope And Integration

- Default to the current branch for small requested changes, especially review follow-ups. Small unrelated changes can share the PR as separate commits, such as a one-file documentation edit.
- Commit requested changes in focused commits on the current branch as the work proceeds. Offer to split the work into another branch or PR when it becomes substantial or clearly drifts from the branch's original purpose. If the user agrees, move the agreed commits and rewrite the existing branch as needed.
- When the task requires updating a feature branch to its base, prefer rebasing. Check before merging the base into the feature branch. Get agreement before rewriting a published branch others use, and follow explicit repository rules. A branch being behind its base does not by itself require an update.

## Worktree Setup

Work in a worktree, on a branch. Don't work in the repository's main checkout unless the user asks you to; a project's AGENTS.md can also say to work in the main checkout or commit straight to the default branch, and then no worktree or branch is needed. When a session starts its first task, work in the worktree the user points it at, such as one holding a PR that another agent wrote or reviewed, and stay on that branch. Otherwise make a worktree without asking. For the rest of the session, reuse that worktree. When a split is agreed or one PR is stacked on another, commit what is in progress and create the new branch in the same worktree. Start separate work from `origin/<default-branch>` and stacked work from the current branch. Create another worktree only when the user asks for one, or when two branches must be checked out at once.

Before creating each worktree, run `git fetch origin` when that remote is configured, even for a stacked branch or an explicit starting revision. If the configured fetch refspec omits the default branch, fetch it explicitly with `git fetch origin +refs/heads/<default-branch>:refs/remotes/origin/<default-branch>`. If fetching fails, report it and leave the local default branch alone. Make any use of a cached base explicit.

After a successful fetch, follow [Updating The Default Branch](#updating-the-default-branch). Then, to set up the worktree, run these steps from an existing checkout:

1. **Get the destination.** Run `agt worktree path <name>`. It prints the absolute path to `<project-root>/.worktrees/<name>`, even from a linked checkout.
2. **Create the checkout.** Use the runtime's required creation method and use the destination from step 1 when the runtime accepts it. With plain Git, run `git worktree add --no-track -b feature/<name> <destination> <base>`. Use `origin/<default-branch>` as the base unless the task specifies another starting revision or builds on unmerged work. Leave submodules uninitialised until preparation. Uncommitted edits and ignored machine-local configuration stay in the original checkout.
3. **Prepare it.** From the original checkout, run `agt worktree prepare <name> <actual-path>` with the absolute path where the new checkout was created. AgentTools moves it to the destination if needed, then initialises submodules and resolves dependencies. Use the final absolute path printed by the command. If preparation fails after the move, retry with the retained path named in the error. Use `agt prepare` again after dependency changes or cleaning.
4. **Attach the prepared worktree.** If the runtime supports worktree attachments, attach the current session to the final path unless it is already attached there. In Codex, use `create_attachment` with `attachment_type: "worktree"` and the final `path`, or `attach_worktree` where that tool is available. When the checkout moved, attach at the final path before removing the stale attachment. If attachment fails, continue from the final path explicitly and report the integration limit. In Claude Code, skip attachment and continue from the final path.

Follow the runtime's authorization process for each write. Git worktree creation writes repository metadata. AgentTools preparation may move the checkout, write Git metadata and evaluate package manifests. Request outside-sandbox execution for the individual command where those writes require it. AgentTools runs with the caller's permissions. Preparation leaves builds and tests to `swift:validation`.

### Updating The Default Branch

After fetching, bring the local default branch up to date with `origin/<default-branch>`. Find the checkout that is on it with `git worktree list --porcelain`. If there is none, leave the branch alone. Otherwise run these steps in that checkout:

1. **Check that nothing is using it.** Leave the checkout alone if you know that another session, a build or a validation run is working in it.
2. **Check that it is clean.** Confirm the branch, then run `git status --porcelain --untracked-files=all --ignore-submodules=none`. If it prints anything, leave the checkout alone and report what it printed.
3. **Fast-forward it.** Straight after that check, run `git merge --ff-only --no-autostash --no-overwrite-ignore origin/<default-branch>`. It changes nothing when the branch is up to date or ahead, and refuses when the branch has diverged. Report a refusal and leave the checkout alone.
4. **Update its submodules.** If the branch moved, run `git submodule update --init --recursive`, then repeat the status check. Report a failure or anything the check prints, because later sessions will skip the checkout until it is clean.
5. **Install new shared guidance.** If the branch moved and the checkout is `~/.local/share/agents`, run `agt refresh` there and report the plugin versions it installed. Claude Code reads its plugins from that checkout, while other runtimes keep using their installed copies until the refresh.

Never switch branches, reset, stash or force an update to make this work.

## History And Cleanup

- Stage only the task's changes. Leave unrelated work in the working tree or index alone. Before pushing, inspect the commits the push would publish. If the push includes earlier unpublished work outside the requested scope, list those commits and get direction first.
- Proactively offer to remove branches and worktrees that appear obsolete. Name the candidates and why they look obsolete. Once removal is authorised, verify that each branch is merged into its intended base. For each remote branch, use a lease pinned to the remote head you inspected so a concurrent update prevents deletion.
- Retry a plausible transient GitHub connection or authentication failure once before diagnosing local SSH configuration. Diagnose repeated failures from the actual output.

## Commit Identity

Commits carry the user's identity as both author and committer. Never commit as the
agent, and never add co-author, "generated with" or other agent attribution lines to
commit messages, PRs or release notes. A rebase, amend or cherry-pick records the
configured committer on every commit it rewrites, so an environment configured with the
agent's identity, as cloud sessions can be, puts the agent in history without any
attribution being added.

- Before committing, rebasing, amending or cherry-picking, check `git var GIT_AUTHOR_IDENT`
  and `git var GIT_COMMITTER_IDENT`. If either names the agent, take the user's name and
  email from the base branch's existing commits and set `user.name` and `user.email` for
  the repository. Environment variables such as `GIT_COMMITTER_NAME` override that
  configuration; when they are set, pass the user's identity with each command instead.
- Before pushing, list `git log --format='%h %an <%ae> | %cn <%ce>' <base>..HEAD`. If any
  commit names the agent as author or committer, rewrite those commits with the user's
  identity before pushing, and report the rewrite.

## GitHub Workflows

Read only the references relevant to the task:

- For repository, PR, or issue orientation, read [references/github-triage.md](references/github-triage.md).
- For PR creation, editing, or merging, read [references/pull-requests.md](references/pull-requests.md).
- For drafting, editing, or publishing a release, read [references/draft-releases.md](references/draft-releases.md).
- For validation when committing, pushing, preparing or merging a PR, or publishing a release, read [references/validation.md](references/validation.md).
- When writing or editing a PR description or release notes, read [references/github-writing.md](references/github-writing.md).
- For unresolved review feedback, read [references/review-comments.md](references/review-comments.md).
- For failing GitHub Actions checks, read [references/github-actions-ci.md](references/github-actions-ci.md).

When changing GitHub Actions workflows, include `agt format --check` in your checks, even in repositories without Swift files. It runs `actionlint` when it is installed. Do not install it just for this check. Check the workflow result and report any skip. One strict check of the final changes is enough.
