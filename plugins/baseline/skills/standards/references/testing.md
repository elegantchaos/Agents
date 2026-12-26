# Testing

## Non-UI Code

- Use red/green TDD. Run the test before changing the implementation and confirm that it fails because the required behavior is missing or incorrect. A build failure, broken fixture, or setup error does not establish the expected failure.
- Run tests, red and green steps included, through the project's canonical validation command in its narrowest targeted mode, such as `agt validate --target` for Swift projects using the `swift:validation` skill. Do not bypass it with a direct test runner when it supports the job.
- Ensure that new code has high test coverage.
- Consider adding unit tests for older code to improve coverage.
- Tests should be deterministic.
- Unit tests should not require network access. Use an injected transport or stub provider for routine tests of any external service, including metered APIs.
- Unit tests should be fast, with a predictable duration.
- Put essential live checks in a deliberately configured integration suite.
- When proving that a test added after a fix catches the regression, use an isolated copy or undo only the temporary edit that restored the faulty behaviour. Preserve the rest of the working diff.
- Focus testing on changed behavior, important failure paths, and regression risk rather than chasing raw coverage numbers.
- Test observable behavior through stable interfaces. Tests should detect incorrect results without depending on the implementation's internal structure. Prefer cheap real collaborators over extensive mocking.
- Keep fixtures, factories, and test helpers simple and local unless repeated reuse justifies sharing them.
- Isolate tests from mutable state left by other tests or previous runs, including preferences, caches, files, and environment settings. Give each test ownership of the state it changes.
- Control clocks, randomness, and external services where their variability affects the result. Introduce only the test support needed for the behavior being verified.
- For refactoring that preserves behavior, use existing tests to establish correctness and add tests where meaningful coverage is missing.
- Review existing tests as part of the change. Remove or rewrite tests that merely mirror implementation details, duplicate coverage without testing a distinct behavior or failure mode, or assert incidental formatting or documentation text. Preserve tests where exact output or structure is part of the required contract. Do not add new tests with those weaknesses.
- Avoid sleeps and other time-based synchronization when a more explicit readiness or completion signal is available.
- If relevant tests cannot be run, report the exact gap and the likely risk.

## UI Code

User Interface code may be hard to unit test.

If the platform has a live preview feature (for example, #Preview for SwiftUI), create previews.

If the platform has a UI-testing framework (for example, XCTest UI testing for Swift), use it.
Create UI tests that target important behaviours, state changes, and key navigation.
Create UI when needed to test that an implementation is working as expected.
Avoid creating fragile UI tests that are sensitive to stylistic or layout changes.

Use previews to support fast iteration, but do not treat them as a full replacement for other relevant UI or integration validation.

## Validation Workflow

How to verify that code changes were successful:

1. Use the project's canonical validation command, running the narrowest check that proves the change first.
2. Run broader project checks next.
3. For Swift projects, use the `swift:validation` skill when it applies.
4. If validation cannot run, report exactly what was not validated and why.

## Reporting Guidance

When summarizing work:

- list what checks were run
- list what checks were skipped
- call out meaningful residual risk from skipped validation

# Tooling

- Prefer idiomatic command entry points for the implementation language.
- Prefer one canonical way to run the test suite and linters in CI and locally.
- Avoid duplicating shell wrappers when checked-in scripts or task runners already exist.
- Use our preferred test framework for the implementation language.
- If a new project has no framework choice yet, bias toward the modern, standard idiomatic choice for the implementation language.
- Keep tests close to behavior, name them around observable outcomes, and avoid over-mocking code that can be exercised directly with cheap real objects.
- Prefer the repo's configured linter/formatter. If the repo has no linter yet, keep style conservative and idiomatic for the language.
- Run project commands to respect local environment settings (`swift run`, `bundle exec`, `penv` etc)
- Add or update executable validation when behavior changes: tests for logic changes, lint or format checks for style-sensitive work, and packaging checks for metadata or executable wiring.
