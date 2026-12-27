---
name: language
description: Applies general Ruby guidance outside framework-specific specialist skills. Use when reading, writing, or reviewing Ruby code that needs baseline language, object-model, error-handling, packaging, or tooling guidance.
---

# Ruby

Use this skill for baseline Ruby guidance that sits below framework-specific specialist skills.
It covers Ruby version expectations, object and file organization, idiomatic language usage, error handling, packaging, and validation.

## Required References

Read these before writing, changing, or reviewing Ruby code:

- `references/organization.md`: file layout, object boundaries, and dependency structure.
- `references/language.md`: idiomatic Ruby language and API guidance.
- `references/errors-and-concurrency.md`: exceptions, cleanup, and concurrency boundaries.
- `references/tooling-and-validation.md`: dependency management, linting, formatting, and tests.

## Further References

Read these when the task touches their topic:

- `references/toolchain.md`: Ruby version, Bundler, and packaging expectations.
- `references/sources.md`: primary Ruby, Bundler, and RubyGems sources, for technical decisions that depend on external references, stdlib behavior, packaging rules, or current release support.

If framework-specific behavior is central to the task, treat the relevant specialist skill or project guidance as the source of truth and use this skill only for residual baseline Ruby questions. If source selection, policy guidance, or general engineering tradeoffs are central to the task, pair this skill with `baseline:standards`.

## Checklist

Check every changed Ruby file before reporting work complete:

- Objects have narrow responsibilities.
- Collaborators that hold state, do I/O or vary between environments are injected, and never reached through a global, constant or singleton. Constants hold only fixed values and stateless code.
- Constant names match file paths and namespaces.
- Methods that change state or cause side effects are easy to identify and separate from queries.
- A domain concept with a known set of fields is a value object, never a loose hash or positional array. Hashes are for mappings whose keys are data.
- `rescue` names specific errors, covers the smallest useful unit of work, and never continues silently. `StandardError` is rescued only at an operation's outermost boundary, which reports the error and ends the operation as failed. Nothing rescues `Exception`.
- Cleanup that must always run is in `ensure`.
- External input is validated and normalized where it enters the code.
- No core or third-party class is monkey-patched. The one exception is adding to a well-contained extension point that the project already has, with the tradeoff written down.
- Methods are defined dynamically only where that removes real duplication and the result is still easy to find, test and debug.
- Logic changes have tests, and changes to gem metadata or executables have a packaging check.
- The project's tests and linter have run through its own entry points or Bundler. A project with no linter is reported as a gap.
- New gems remove meaningful complexity, or add something that neither the standard library nor an existing dependency provides.
