# Swift Validation Workflow

Formatting and validation run `agt format` and `agt validate` from AgentTools.

## Choosing A Tool

Build, test and validate with the first of these that can do the job:

1. `agt`.
2. Xcode's MCP tools, such as `BuildProject`, when they are configured and the project is Xcode-based. Make sure they act on the checkout you are working in.
3. `xcodebuild` and related commands, when the project needs Xcode and its MCP tools are unavailable or cannot do the job.
4. SwiftPM commands, such as `swift build` and `swift test`, when the project does not need Xcode.

Move down the list only when the tools above are unavailable or do not support the job. When one of them supports it but fails or is blocked, follow Failure Classification below; using another tool then needs the user's permission.

Say which fallback you used and why. Its result does not count as `agt` validation. When the job is likely to come up again, suggest adding it to `agt`.

## Commands

- Prepare dependencies in an existing checkout without building targets or running tests:
  - `agt prepare`
- List dependency preparation steps:
  - `agt prepare --plan`
- Format Swift files and lint Swift and GitHub Actions workflows:
  - `agt format`
- Check the same files without editing them and fail on findings:
  - `agt format --check`
- Targeted validation of one target, including uncommitted edits:
  - `agt validate --target <target-name>`
- Change-scoped validation of the committed changes against `main`:
  - `agt validate`
- Full validation of the committed tree:
  - `agt validate --full`
- Repeat a committed check at the same commit, [reusing its recorded passes](#reusing-recorded-passes):
  - `agt validate --reuse` or `agt validate --full --reuse`
- Start full validation in the background:
  - `agt validate --full --background`
- Report the background result, or wait for a full pass for the current commit:
  - `agt validate --status`
  - `agt validate --wait --full`
- List the steps validation would run, with their commands, without running them:
  - `agt validate --plan` or `agt validate --full --plan`
- Options:
  - `agt format --help`
  - `agt validate --help`

`agt validate` never modifies the development checkout's source, so always run `agt format` first.

Builds during validation may re-resolve Swift package dependencies and update Xcode and SwiftPM `Package.resolved` files. Keep those updates; do not revert them.

Targeted validation builds the named target from the live checkout, uncommitted edits included, for macOS, and runs the test targets that depend on it. When no package defines the target, it builds the Xcode scheme of that name for macOS.

### Running agt In An Agent Sandbox

Run `agt` as a command on its own: no `cd … &&` prefix, pipe, redirect (including `2>&1`) or command substitution. Change directory in a separate call first, and read results from the summary `agt` prints and the log files it names, not by filtering its output with `grep`, `tail` or `head`.

Running `agt` on its own lets any command-specific runtime rule apply. The effective policy determines whether it runs outside the sandbox. Targeted validation can work in a sandbox. Full validation can be blocked by simulator access or read-only Git metadata. Check the command form and the effective policy when the output indicates a sandbox restriction. Use the runtime's approval process for an exception when required.

Change-scoped and full validation check committed code only. They refuse a checkout with staged, unstaged or untracked changes, including in submodules, so commit first. They also refuse submodule commits that no remote branch contains, because the validation worktree fetches submodules from their remotes: push submodule work first, for example to its `integration/<app>` branch. They build the pinned commit in a separate validation worktree that AgentTools keeps under `.build/agt-validation/`, so later edits or branch switches do not affect a run.

Change-scoped and full validation compare the commit with a baseline: its merge base with `main`. They fetch `main` from `origin` first, then use `origin/main` when local `main` is missing or behind it, and local `main` otherwise. They report the baseline they chose and never move a local branch. If the fetch fails or takes longer than 30 seconds, they warn and carry on with the refs already in the checkout. The result still counts, but the baseline may be out of date, so report the warning with it.

Change-scoped validation selects what the diff from the baseline touched: package targets and their dependent tests, whole packages for manifest, resolution or submodule changes, and the macOS product scheme for app sources and Xcode build inputs. It ignores documentation and other non-build changes. When nothing relevant changed, including on `main` itself, it runs nothing: a foreground run exits successfully but says it produced no validation evidence, and a background run is recorded as finding nothing, which `--wait` does not accept. Never report that, or any change-scoped result, as full validation.

Full validation builds every product scheme for every platform the product supports, then runs, platform by platform, the product's tests and the tests of the local Swift packages that are part of the product, on simulators where needed. By default, packages in git submodules are tested only when the branch has moved the submodule's commit since the baseline; `testSubmodules` can be set to `always` or `never`. Projects configure schemes, platforms, test platforms, submodule testing, and excluded packages in `.agt/config.json`, with per-machine overrides in `.agt/local/config.json`; see `agt validate --help`. Do not create or change these files unless the user asks.

Background validation runs detached, so work can continue while it runs. Its result records the commit and scope it checked. `agt validate --status` reports both. `agt validate --wait --full` waits for a running background validation, then fails unless full validation passed for the checkout's current commit; it also fails when the checkout has uncommitted changes, when a newer run replaced it, or when none has run. Without `--full`, `--wait` accepts a change-scoped pass, so always pass `--full` when a full result is required. A new change-scoped or full run from the same checkout stops a background run that is still going. Targeted validation and other checkouts use separate build directories and locks, so they neither stop it nor wait for it.

Use `agt validate --plan` when you need to know what validation covers, for example to report which schemes, platforms, packages, and tests were checked, or to explain a skipped check. Validation caches what it discovers about the project, so the first run in a checkout is slower than later ones.

Some repositories' `AGENTS.md` still name `rt validate`. It is deprecated; use `agt format` followed by `agt validate`.

## Running Tests During Development

### Prepare Before TDD

For a new worktree, follow `baseline:git`, which owns creation, bootstrap recovery, authorization and runtime integration. For an existing fresh checkout, run `agt prepare` before the first red test.

Preparation resolves dependencies into the same per-package SwiftPM scratch directories and Xcode DerivedData directories validation uses. Product-scheme preparation alone does not warm the separate SwiftPM directories used by targeted tests. It evaluates manifests and may update `Package.resolved`, but does not build targets, run tests or boot simulators. A passing preparation result is not validation evidence.

Some sandboxes deny dependency `.git/config` and `.git/hooks` writes even inside writable checkout directories. Claude's and Codex's protected paths differ by runtime, version and configuration; do not assume every nested `.git` path is denied in both. A writable SwiftPM repository cache does not remove the need to materialise local Git checkouts. An empty Git template directory fixes only sample-hook copying.

Where these restrictions apply to an existing checkout, request approval for one `agt prepare` run outside the sandbox through the runtime's configured approval process, or ask the user to run it. Automatic review can handle that request when enabled; do not add a separate human-confirmation step after it authorises the action. AgentTools does not escalate itself, but standing runtime rules can authorise external execution before the command starts; check effective policy rather than assuming a successful command was sandboxed. Name the command, explain that it evaluates dependency manifests, and keep ordinary builds and tests inside the sandbox unless the user has authorised a specific exception. Do not add a standing exception unless the user explicitly authorises one.

Repeat preparation after dependency graph changes, switching to revisions that need different dependencies, removing checkout directories or `agt validate --clean`. Worktree creation does not copy ignored machine-local configuration; account for any needed settings explicitly. Preparation and targeted validation share a checkout lock: execution requires another operation on that lock to finish. Both `--plan` commands wait for the current lock holder, reporting its PID and operation. On a clean checkout with build inputs, `agt prepare` also prepares the paired validation worktree. Check the output for a skipped pair, for example when validation is running or a submodule commit is unpushed. Committed validation prepares any remaining dependencies as it runs. Retain a partially prepared checkout and use the reported resume command. Report remaining failures as external blockages or source failures according to their evidence.

Run every test through `agt validate`, including the failing and passing steps of red/green TDD. Use another runner only as Choosing A Tool allows: `agt` is the approved workflow, and inside an agent's sandbox it turns off SwiftPM's and Xcode's own sandboxes, which otherwise fail when nested.

For a red or green step, run `agt validate --target <target-name>`, naming the target under test. It builds that target and runs every test target that depends on it, so the new test's failure and its neighbours' results arrive together. Red and green steps are uncommitted, so they always use `--target`. `agt` has no per-test filter; run the whole target.

If `agt` itself is blocked, classify the blockage as described under Failure Classification. Do not fall back to another runner, or step outside the sandbox to run one, without the user's permission.

## Required Workflow

Run `agt format` after every change. It formats and lints Swift files and checks GitHub Actions workflows when `actionlint` is available. Read the findings even on a pass and report skipped checks. Fix every finding, including those in files you did not change. Work is not complete until `agt format --check` passes. Put formatting and fixes outside the requested change in their own commit, following the modernization rule in `baseline:standards`.

Then, after each meaningful code change, run `agt validate --target <target-name>` for each target the change touched. After committing, run `agt validate` to check everything the branch's commits touched. Fix source failures and report the checks that ran and any gaps. Follow `baseline:git` for publication, readiness and merge gates.

To start a full run in the background, commit first, then use `agt validate --full --background` on the intended revision. Use `agt validate --status` to report the run's scope, commit and outcome.

Use `agt validate --wait --full` on a clean checkout of the tested commit to confirm a passing full background result. If it reports a different revision, read the recorded result with `agt validate --status` and inspect `git diff --name-only <validated-commit> HEAD` using the reuse rule in the `baseline:git` validation reference. Run full validation on the current head if there is no passing result that qualifies. Use `--status` or `--wait --full` to check an existing background run. A new foreground run stops and replaces it.

When CI does not enforce full validation, confirm the local result before merging.

Passing targeted or change-scoped validation is not full validation; report which one ran.

If validation fails, stop the standard Swift validation, analyze the output, and report the failure clearly. Do not treat successful earlier stages as a successful validation result. For example, if formatting passes but the workspace build fails, report `agt validate` as failed.

### Reusing Recorded Passes

When repeating a committed check in the same checkout at the same commit, use `agt validate --reuse` or `agt validate --full --reuse` if earlier evidence is sufficient. Ordinary committed runs save each step that passes without warnings. With `--reuse`, AgentTools checks the recorded inputs for each step and runs any that do not match. A new commit in the main repository requires fresh execution, even if no submodule has moved.

For a fresh run, omit `--reuse` or pass `--no-reuse`. Do this when investigating flaky tests, checking mutable services, simulator state or external files, or when you need the build products. `--clean` forces execution. Targeted checks always run against live inputs and neither save nor reuse passes.

The `baseline:git` rule for accepting an earlier full result when intervening changes cannot affect validation is a separate judgement about the diff. It does not make the new commit eligible for `--reuse`.

## Failure Classification

Classify a validation failure before deciding what to do next.

A source failure is caused by code, tests, project configuration, or generated project inputs within the requested change's scope. Examples include compiler errors, test failures, linter failures, and incorrect build settings.

When a source failure can be corrected within the user's request without a material design decision, fix it and rerun the failed validation command. Otherwise, report the failure and ask the user for direction.

An external blockage prevents validation without indicating an error in the changed source. Examples include a locked build database, a missing SDK, unavailable credentials, an unavailable service, or a network failure.

A dependency clone or checkout failing with `Operation not permitted` or `Permission denied` on `.git/config`, `.git/config.lock` or `.git/hooks` is a dependency-preparation blockage. Follow Prepare Before TDD above: request approval for `agt prepare` outside the sandbox, or ask the user to run it, then retry the same `agt validate` command inside the sandbox. Do not rerun the entire validation outside merely to populate dependencies. Cache permissions and network failures are separate failure classes; preparation advice does not fix them.

A sandbox that denies writes to `~/Library/Caches/org.swift.swiftpm` or the per-user clang module cache ("Operation not permitted") is an external blockage. Ask the user to run `agt sandbox configure` and start a new session. That command lets Claude Code's and Codex's sandboxes write those caches.

For other suspected external blockages, follow the diagnosis guidance in `COMMON.md` for a retry of the same check in an authorised context. If it still fails, report the validation as blocked and identify the blocker and skipped stages. Request permission before changing environment configuration or using a different check as a fallback.

Before separate fallback verification for an external blockage, ask the user for permission, naming:

- the exact fallback command;
- why the standard validation did not complete;
- what the fallback can verify; and
- what it cannot verify.

When the user approves a fallback for a specific project and failure class, remember that approval for future occurrences of the same failure class in that project. Do not extend it to different fallback commands or different validation failures.

After approved fallback verification completes, report it separately from the blocked validation and retain the residual risk from the skipped validation stages.

## Output Checklist

Identify any `REUSED` steps separately from fresh passes. Give their original commit and UTC date and state the scope of the check.

If the validation command succeeds, produce minimal output confirming success. Warnings in our own code are failures, even when `agt` reports a pass; fix them before reporting success. The only exception is a warning group that the target's own settings allow, with a comment giving the reason, as `swift:language` describes. Report it as allowed, with the target, the group and the reason. The same warning in any other target is a failure. If dependencies produced warnings, mention that without listing them, and offer details.

If the validation command fails, produce output that includes:

- commands run
- pass/fail per command
- the first failing stage and its relevant error
- skipped checks and reasons
- residual verification risk
- suggested fixes for any warnings
- suggested fixes for any failures
- suggested next steps based on the results

## AgentTools

We own the `agt` command, and the source code can usually be found in `~/Developer/Projects/AgentTools`.

If validation fails due to blockages or other structural problems, consider whether `agt format` or `agt validate` could be improved to prevent them.

If there are improvements that could be made to `agt format` or `agt validate`, suggest them.
