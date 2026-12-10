# Pull Request Workflow

## Rules

- Make every change to `main` through a pull request. Keep direct pushes and local merges off `main`.
- Inspect branch protection or rulesets when relevant. Configure them only when requested. Do not require a full-validation status check until CI actually runs it reliably for the repository.
- Full validation gates merge where the repository requires it. Before merging, verify a passing full result for the PR's latest commit that affects build or validation inputs. Record the result and tested commit on the PR. Inspect the actual diff before reusing a result after later edits. Prose and source comments qualify when they leave build and validation inputs unaffected. Comments can affect generated output or checks.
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
4. Write a concise, factual description explaining the change and its purpose, with explicit validation results and gaps.
   - Open with one short paragraph a reviewer can read in seconds: what changed, why, and anything they must act on, such as a validation gap or merge prerequisite. Keep it visible.
   - Put the remaining detail, such as per-file changes, reasoning and full validation results, in a collapsed block after it. Use `Details` as the summary text, never a model or agent name. Leave a blank line after `</summary>` and before `</details>`, or GitHub shows the Markdown inside as plain text. Omit the block when the paragraph already says everything.

     ```markdown
     <details>
     <summary>Details</summary>

     ...

     </details>
     ```

   - Use a structured body argument when a suitable connector supports the operation.
   - For `gh pr create` or `gh pr edit`, write the body safely to a UTF-8 file with real newlines and pass `--body-file`. Do not use inline `--body` for multiline Markdown.
   - Use file tools, a quoted heredoc, or a proper argument API to create the file without interpolating backticks, dollar signs, or command substitutions. `--body-file` does not make an unsafe file-writing command safe.
   - Store the file in the harness-provided scratchpad directory, otherwise `<repository>/.build/tmp/`. Create the directory if needed; do not use a system temporary directory.
5. Create the PR as a draft, or edit the intended PR using the selected interface. When the current task is finished, offer to mark it ready for review.
6. Read back the final remote title, body, URL and draft state through the connector or `gh pr view --json title,body,url,isDraft`. Verify content, line breaks and the intended readiness state.
