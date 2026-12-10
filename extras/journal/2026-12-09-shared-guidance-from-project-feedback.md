# Shared Guidance From Project Feedback

[SG1](../work/SG1%20Shared%20Guidance%20From%20Project%20Feedback.md) moved from proposal to drafted wording in [Agents PR #66](https://github.com/elegantchaos/Agents/pull/66). The draft gives each shared rule an owning file and updates the baseline plugin to 0.8.42 and Swift to 0.12.5 in both runtime manifests.

- Git owns publication, readiness and merge gates. The Swift validation skill owns the AgentTools commands and the evidence they produce. The effect on build and validation inputs determines whether a full result still applies after an edit.
- The approval rule covers material behavioural choices even when the code change is small. A diagnostic retry uses the same check in an authorised context. The deletion rule reserves existing files outside the working tree for Sam and lets an agent clean up its own scratch files.
- A general correction can prompt a shared guidance proposal. Recording it as memory follows the runtime's rules. Decision prerequisites come first, with review before published identifiers are renumbered.
- The logging rule follows Logger's implementation. A channel is disabled by default and `debug(_:)`'s release implementation skips the logging and message evaluation. The wording covers useful diagnostics in touched code.

[AgentTools PR #28](https://github.com/elegantchaos/AgentTools/pull/28) records the scheme metadata and stale resource layout cases on the AgentTools roadmap. The SG1 draft is open for wording review. Bookish-specific validation policy, simulator-driving guidance and the greeting note remain outside SG1.

## 10 December Follow-Up

Sam clarified that agents should offer to merge eligible PRs and offer to draft and publish releases at the appropriate points. The Git workflow now makes those offers explicit and preserves prior authorisation for the action.

The Git skill selects its [writing reference](../../plugins/baseline/skills/git/references/github-writing.md) for descriptions and release notes and its [validation reference](../../plugins/baseline/skills/git/references/validation.md) for required checks, revision coverage and result reuse. The PR and release workflows own their respective remote objects and state changes. The Swift workflow describes how to use AgentTools to run and confirm the checks.

Sam clarified that small requested changes can share the current branch even if they are unrelated to the original PR. The Git skill calls for focused commits on that branch, an offer to split substantial or drifting work, and moving commits after agreement.
