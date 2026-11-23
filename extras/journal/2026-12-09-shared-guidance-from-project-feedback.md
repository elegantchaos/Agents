# Shared Guidance From Project Feedback

[SG1](https://github.com/elegantchaos/Agents/blob/6d052be84d638066fd2ae314f2c9e994c574011f/extras/work/SG1%20Shared%20Guidance%20From%20Project%20Feedback.md) moved from proposal to drafted wording in [Agents PR #66](https://github.com/elegantchaos/Agents/pull/66). The draft gives each shared rule an owning file and updates the baseline plugin to 0.8.42 and Swift to 0.12.5 in both runtime manifests.

- Git owns publication, readiness and merge gates. The Swift validation skill owns the AgentTools commands and the evidence they produce. The effect on build and validation inputs determines whether a full result still applies after an edit.
- The approval rule covers material behavioural choices even when the code change is small. A diagnostic retry uses the same check in an authorised context. The deletion rule reserves existing files outside the working tree for Sam and lets an agent clean up its own scratch files.
- A general correction can prompt a shared guidance proposal. Recording it as memory follows the runtime's rules. Decision prerequisites come first, with review before published identifiers are renumbered.
- The logging rule follows Logger's implementation. A channel is disabled by default and `debug(_:)`'s release implementation skips the logging and message evaluation. The wording covers useful diagnostics in touched code.

[AgentTools PR #28](https://github.com/elegantchaos/AgentTools/pull/28) records the scheme metadata and stale resource layout cases on the AgentTools roadmap. The SG1 draft is open for wording review. Bookish-specific validation policy, simulator-driving guidance and the greeting note remain outside SG1.

## 10 December Follow-Up

Sam clarified that agents should offer to merge eligible PRs and offer to draft and publish releases at the appropriate points. The Git workflow now makes those offers explicit and preserves prior authorisation for the action.

The Git skill selects its [writing reference](../../plugins/baseline/skills/git/references/github-writing.md) for descriptions and release notes and its [validation reference](../../plugins/baseline/skills/git/references/validation.md) for required checks, revision coverage and result reuse. The PR and release workflows own their respective remote objects and state changes. The Swift workflow describes how to use AgentTools to run and confirm the checks.

Sam clarified that small requested changes can share the current branch even if they are unrelated to the original PR. The Git skill calls for focused commits on that branch, an offer to split substantial or drifting work, and moving commits after agreement.

### When A Decision Record Earns Its Place

Sam asked for fewer decision proposals. The records skill now asks for a distinct binding rule and concrete future work that must follow it before the agent proposes a record. The same test applies to backfills. The examples come from Bookish's journal and current decision log.

- The draft entry-query decision was dropped at Sam's suggestion. Datastore expansion and identifier-only observations followed existing commitments. The query contract and its rationale belonged in Datastore Design. [Entry Queries](https://github.com/elegantchaos/Bookish/blob/51cd185297321ca88297a219e7c6226bc7a906ce/Extras/Journal/2026-10-28-l3a-entry-queries.md#follow-up-design-record)
- At Sam's request, the review of 49 records moved seeding and interrupted-seed recovery into Catalogue Model, and package responsibilities into Architecture. Sam later had the list membership and entry-identity record removed after its contract and alternatives moved into List Design. [Decision Log Review](https://github.com/elegantchaos/Bookish/blob/51cd185297321ca88297a219e7c6226bc7a906ce/Extras/Journal/2026-11-11-decision-log-review.md) and [Decision Log Cleanup](https://github.com/elegantchaos/Bookish/blob/51cd185297321ca88297a219e7c6226bc7a906ce/Extras/Journal/2026-11-11-decision-log-cleanup.md)
- Lenient date lookup stayed in Capture Design. It needed a local rule, and preserving that rule did not require a separate policy for other components. [Lenient Lookup Publication Dates](https://github.com/elegantchaos/Bookish/blob/51cd185297321ca88297a219e7c6226bc7a906ce/Extras/Journal/2026-11-18-lenient-lookup-dates.md)
- Commands earns a record because every new action and invocation surface must use the same action boundary. Review-first cleanup earned one when the rule covered future inference across cleanup, lookup, capture and recognition. [Use Commands as the application action abstraction](https://github.com/elegantchaos/Bookish/blob/51cd185297321ca88297a219e7c6226bc7a906ce/Extras/Decisions/0006-commands-as-application-action-abstraction.md) and [Decision Log Review](https://github.com/elegantchaos/Bookish/blob/51cd185297321ca88297a219e7c6226bc7a906ce/Extras/Journal/2026-11-11-decision-log-review.md#outcome)

### Implementation Guidance Wording

The implementation reference keeps the existing compatibility rule. It tells agents to check the dependency's existing API and get approval before changing its public contract for a consumer task. Callers rely on published guarantees, and READMEs and comments explain the behaviour their readers need. The rules stand on their own across projects and languages.

### Judging Future Work

Sam clarified that the test for a decision record is whether future work that will follow the rule is reasonably likely in the project's context. The records skill now uses a command pattern for future application actions and a shared parser contract for a project likely to add formats as standalone examples.

Sam also clarified that existing projects can adopt a decision log for future decisions. The records and refresh guidance make historical backfill a separate offer.

### Starting Full Validation Early

Sam clarified that a full validation run can start in the background while the need for a full pass is still open. The Git guidance permits starting early and continuing other work. The Swift guidance supplies the AgentTools command.

### File Cleanup

Sam clarified that agents can offer to delete existing files outside the working tree once they have checked that the files are no longer needed and can explain why. Deletion requires approval. Cleaning up scratch files created for the task has a separate instruction.

### SG1 Closeout

Sam merged the reviewed wording in [Agents PR #66](https://github.com/elegantchaos/Agents/pull/66). [Agents PR #62](https://github.com/elegantchaos/Agents/pull/62) integrates the review evidence guidance and closes [SG1](../work/Done/SG1%20Shared%20Guidance%20From%20Project%20Feedback.md). The integration preserves the requirement to read each applicable skill and all its references in every review mode.
