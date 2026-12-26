# Guidance Contradictions

The [December skill review](2026-12-25-skill-review-fixes.md) found six places where the shared skills disagreed. Settling them raised two more. Sam decided all eight one at a time, and each now has one owner. [GC1](../work/Done/GC1%20Guidance%20Contradictions.md) lists the outcomes and where each rule lives.

## What Changed

- **Dispatch queues** are allowed only where an API requires one.
- **Old idioms in our code** are converted wherever they are found. A conversion that would swamp the requested change goes first, in its own PR. Two narrower options were considered: converting only what the work touches, which Sam found too narrow, and converting only on request.
- **Stored data** is preserved once software is released, which includes a beta given to anyone other than us. The older rule, that data can be reset, was written to stop needless migrations during development, and it still applies there. Migrations start only from released versions.
- **Builds** go through `agt` wherever it supports the job, then Xcode's MCP tools, `xcodebuild` or SwiftPM. `COMMON.md` now states the principle: repeatable work belongs in a tool, so that agents do not make the same decisions again.
- **Review reports** have one format, for two readers. The user gets a verdict, decisions and a list of actions before any detail. The agent that makes the fixes gets an ID, every location, the cause, the constraints and a completion check for each finding.
- **Review reading** exempts `refresh`, `summaries` and `tools` by name. Everything else stays compulsory, because a review that chose its own reading missed several findings in November.
- **Lint findings** are all fixed, in any file.
- **Warnings are errors** in every Swift target, including tests and deprecations. Sam added this alongside the lint rule.
- **A focused check** answers a question about one named topic in chat. Only the user can ask for one.

## Evidence

- None of 83 saved review reports in Bookish, Stack and ReleaseTools used the format that the concurrency, testing and SwiftData skills asked for. Bookish's closing records had about 100 rows for actions that the reports had placed in Codebase Effect or Not Checked, which is why the new Actions table includes them.
- None of those reports' findings cited `refresh`, `summaries` or `tools`, which made up about 6,000 of the 51,000 words that a Swift review had to read.
- On `main`, six of eight projects had no lint findings. Panes had 126 and another project 117, and `agt format` cleared all of them in a scratch copy.
- Building the Swift packages of Bookish, Stack, AgentTools, ReleaseTools, Commands and Logger for macOS gave three compiler warnings, all for one deprecated call in Stack.

## Checked With Swift 6.4.4

- `.treatAllWarnings(as: .error)` works in library, executable and test targets. It does not affect dependencies.
- A package that fails on its own warnings still builds for a project that fetches it by URL.
- Settings apply in order, so the manifest loop puts the shared settings first. With them last, a target's own exception was overridden.

## Not Done

- No project has been changed to follow these rules.
- iOS builds, app targets and the two projects with lint findings were not checked for warnings.
- The report format was tried on the summary and one finding of an old review. No full review has used it.
- `agt format` and `agt validate` report lint findings and warnings, and still pass. Making them fail belongs in AgentTools.
