# Pull Request Workflow

## Rules

- Make every change to `main` through a pull request. Keep direct pushes and local merges off `main`.
- Inspect branch protection or rulesets when relevant. Configure them only when requested. Do not require a full-validation status check until CI actually runs it reliably for the repository.
- Before merging, verify that the repository's required validation has passed. Reuse an earlier pass only if none of the files changed since the tested commit can affect the validation result. Record the result and tested commit on the PR.
- Follow project-specific checks for marking a PR ready.
- Honor established change scope. Inspect status and the diff, stage explicit paths, and preserve unrelated work. Ask only when ownership or intended scope is ambiguous; do not default to `git add -A` in a mixed tree.
- Push the intended head before creating a PR or publishing new commits. Editing only a PR title or body does not require a push.
- If a required push fails, stop the dependent PR operation and report the exact push error.
- Create new PRs as drafts. When the current task is finished and the intended work and validation are complete, offer to mark the PR ready for review; wait for the user to agree before changing its state. This lets automatic reviews run on the completed work.
- Proactively offer to merge a PR, including an upstream PR, when the work has been reviewed as required, its merge checks have passed, and merging fits the current task. Name the PR in the offer. If the user has already authorised the merge, proceed once those conditions hold.

## Workflow

1. Resolve the repository, head branch, base branch, and authorized change scope.
2. Inspect divergence from the intended base. Integrate the base when needed for authorized work; being behind alone does not require an unsolicited pull.
3. Use targeted or change-scoped checks appropriate to the change when committing, pushing or opening a draft. Report results and gaps and publish the intended head without waiting for full validation unless the project requires it at that stage. When preparing a PR for merge, start the required full check on the intended revision in the background if supported and name the revision it checks. Wait when the user asks for the result or an authorized action requires it.
4. Write the PR description. Explain what changed, why, the validation results and gaps, and any action needed from the reviewer.
5. Create the PR as a draft, or edit the intended PR using the selected interface.
6. Read back the final remote title, body, URL and draft state through the connector or `gh pr view --json title,body,url,isDraft`. Verify content, line breaks and the intended readiness state.
