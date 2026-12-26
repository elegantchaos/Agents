# Tooling and Validation

Use this file when choosing dependency, linting, formatting, and test practices.

- Follow the repo's existing command entry points first, such as `bin/setup`, `bin/test`, `bundle exec rake`, `bundle exec rspec`, or `bundle exec ruby -Itest`.
- Prefer one canonical way to run the test suite and linters in CI and locally. Avoid duplicating shell wrappers when checked-in scripts or task runners already exist.
- Use the project's established test framework. If a new small library has no framework choice yet, bias toward the standard-library-friendly option that keeps setup minimal unless the repo has a stronger convention.
- Keep tests close to behavior, name them around observable outcomes, and avoid over-mocking Ruby code that can be exercised directly with cheap real objects.
- Prefer RuboCop or the repo's configured linter/formatter rather than ad hoc style debates. If the repo has no linter yet, keep style conservative and consistent with nearby code, report the gap, and offer to add RuboCop.
- Run project commands through Bundler so the same gem versions are used in local and CI environments.
- Add or update executable validation when behavior changes: tests for logic changes, lint or format checks for style-sensitive work, and packaging checks for gem metadata or executable wiring.
- Keep dependency additions justified. Every new gem should remove meaningful complexity or supply capability the standard library or existing dependency graph does not already cover.
