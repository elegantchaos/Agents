# Validation For Pull Requests And Releases

Verify that the repository's required validation has passed before merging a PR or publishing a release. Check that the result covers the intended revision and the required checks. Reuse an earlier pass only if none of the files changed since the tested commit can affect the validation result.

- Use targeted or change-scoped checks appropriate to the changes when committing, pushing or opening a draft PR. Publish the intended head without waiting for full validation unless the project requires it at that stage.
- Follow the project's readiness checks before marking a PR ready for review.
- Start full validation in the background on the intended revision when it could save time, even before you know whether a full pass will be needed. Name the revision it checks and continue other work. Wait when the user asks for the result or an authorised action requires it.
- Use the resolved release target commit when checking which release validation results apply.

Report which checks ran, the tested commit, the results, and any gaps. Record the passing result and tested commit on the PR before merging. Include the applicable results in the release handoff.
