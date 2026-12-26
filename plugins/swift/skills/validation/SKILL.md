---
name: validation
description: Run tests, formatting and validation for Swift repositories, using AgentTools (`agt format` and `agt validate`, formerly ReleaseTools' `rt validate`) wherever it can do the job. Use whenever tests need to run, including the failing and passing steps of red/green TDD, and when code has been changed. It reformats code, runs linters, builds relevant targets, and executes tests to ensure code quality and functionality.
---

# Swift Validation

Run tests, formatting and validation for Swift repositories through AgentTools, falling back to other tools only for work it does not support.

Read `references/workflow.md` before running validation.

## Scope

Use this skill for Swift repositories. `agt validate` replaces the deprecated `rt validate`.

Do not use it for Python, Ruby, JavaScript, or other non-Swift projects unless that project explicitly adopts `agt validate` as its validation command. Use the repository's documented language-specific validation workflow instead.

## Use This Skill When

- tests need to run during development, including each red and green step of TDD
- code has changed in a Swift repository
- you need a standard narrow-to-broad validation pass
- you need consistent reporting for passed, failed, or skipped validation

## Workflow

1. Run commands from the repository root.
2. Prepare a fresh checkout before the first test run, as described in `references/workflow.md`. Follow the `baseline:git` worktree setup steps for a new checkout. Use `agt prepare` to refresh dependencies in an existing checkout.
3. Follow the Swift validation workflow in `references/workflow.md`.
   Run every test through `agt validate`, using `--target` for a single target. For work `agt` does not support, follow the order under Choosing A Tool in `references/workflow.md`.
   Run `agt` as a command on its own, without a `cd` prefix, pipe or redirect, so any runtime rule for that command can apply. See `references/workflow.md` for execution and approval details.
4. After `agt format`, read its lint findings. It reports PASS even when it finds problems; fix every finding, whichever file it is in, before validating.
5. Report results using the output rules in `references/workflow.md`.

## References

- `references/workflow.md`: which build tool to use, command list, targeted test runs, format-then-validate workflow, and output checklist
