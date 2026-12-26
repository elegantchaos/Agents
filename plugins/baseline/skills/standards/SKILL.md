---
name: standards
description: Applies shared coding standards, engineering principles, code-quality guidance, implementation guidance, formatting, scripting and testing rules. Use when reading, creating, refactoring, or reviewing code.
---

# Coding Standards

Use this skill as the baseline for software work.
It covers code quality, engineering principles, change strategy, repository hygiene, interface design, maintainability, and source-selection guidance that should stay consistent across languages.

## Required References

Read these before writing, changing, or reviewing code:

- `references/good-code.md`: quality criteria covering code, tests, docs, and maintainability.
- `references/principles.md`: design, abstraction, and architecture tradeoffs.
- `references/implementation.md`: change scope, precedence, compatibility, interfaces, documentation, comments, formatting, linting, structure, and cleanup.
- `references/testing.md`: unit, integration and UI test coverage, and UI previews.

## Further References

Read these when the task touches their topic:

- `references/scripting.md`: repository-maintained scripts, automation, and task runners.
- `references/external.md`: external references, vendor APIs, language semantics, and policy guidance.
- `references/shared-code.md`: finding and judging code that our other projects or shared packages already have. Read it when adding code whose job another project could also need.

## Design Before Coding

Before editing anything larger than a small local fix, answer these questions. Search the whole codebase for the answers, including code that shares no names with the task.

- **Existing home.** Which type, service or module already owns this responsibility, state or rule? Extend it instead of adding a second one beside it.
- **General mechanism.** Could an existing mechanism handle this case if one of its restrictions were lifted? A fixed type, static member or non-optional field may be the only reason a special case seems necessary.
- **Obsolete parts.** Which types, states, layers, settings, tests or documents will this change make unnecessary? Include removing them in the work.
- **Simplification.** Once the change is in place, can the design use fewer states, representations, layers or separately maintained facts?
- **Duplication.** Does the same rule, state or transformation already exist elsewhere, perhaps under another name? Give it one owner. Leave code alone when it only looks similar and serves a different contract.
- **Other projects.** Could another of our projects need this too? If so, check whether a shared package or another project already does it, as `references/shared-code.md` describes.

State the chosen design, and what it replaces, in the plan before coding. If the answers lead beyond the request or add complexity to the existing design, follow Change Strategy in `references/implementation.md`. Return to these questions when the implementation shows that an answer was wrong.

## Debugging

When tracking down a bug or regression, read every reference of every relevant skill, including
the further references, not only the required ones: the deepest context gives the best chance of
recognising the cause. Observation that changes no behaviour, such as logs, view-update probes or
a reproduction that only records what happens, can come first to locate the failing path. Audit
the code in that path against the guidance before experimenting with changes, including code in
dependencies and code no recent change touched. Test first the
hypotheses the guidance flags, and build any reproduction from a copy of the real code, removing
parts until the behaviour changes. Once a plausible fix is available, verify it in the
application and on the platform where the defect occurred before investing in further
work on a reduced reproduction.

If the task has a language or framework specialist skill, use the guidance here as a baseline. Treat the specialist skill as authoritative for domain-specific detail.

## Checklist

Check the changed files and resulting design before reporting work complete. Apply checks relevant to the work performed; editing guidance does not itself require executing the workflows it describes.

- Where a decision log exists, every record has been considered and applicable constraints checked; conflicts and coverage gaps are reported.
- The Design Before Coding questions were answered before the work started, or the change was a small local fix. The result matches the stated design, or the difference is explained.
- New code whose job another of our projects could need was checked against our shared packages and other projects, and any match is reported.
- Root problems are fixed, and the resulting design is applied consistently without competing implementations or superficial compliance layers.
- Old idioms found in our code are converted throughout the project, first and in a PR of their own when they would make this one hard to review.
- Compatibility support is explicitly requested. Data from released versions, which include betas given to anyone other than us, is preserved, with migrations only from those versions. Unreleased data has no preservation machinery.
- New external dependencies have explicit permission and clear justification.
- Where applicable, failure, cancellation, partial completion, and resource cleanup follow the operation's contract. For an operation with several steps, the state left by a failure at each step has been worked out, and tests cover the steps that can leave partial work.
- Changed behavior has meaningful tests. For non-UI behavior, the expected failure was observed before implementation.
- Existing tests affected by the change meet the testing guidance; implementation-mirroring or redundant tests have been removed or rewritten.
- Documentation and comments describe current behavior. Every type and member, including private ones, has a documentation comment; significant type comments explain concrete responsibilities, owned state, and intended use, verified against the implementation.
- No obsolete code, duplicated logic, or stale comments remain from the change.
- The project has no lint findings, including warnings and findings in files this work did not change.
- Required validation has passed before claiming completion. Report failed or skipped checks and their residual risks explicitly.
