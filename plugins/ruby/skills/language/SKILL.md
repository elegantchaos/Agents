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

- Objects have narrow responsibilities, and collaborators are injected instead of reached through globals, constants or singletons.
- Constant names match file paths and namespaces.
- Methods that change state or cause side effects are easy to identify and separate from queries.
- Domain concepts use small value objects instead of loose hashes or positional arrays.
- `rescue` names specific errors, covers the smallest useful unit of work, and never continues silently. Cleanup that must always run is in `ensure`.
- External input is validated and normalized where it enters the code.
- No new monkey-patching or metaprogramming without a clear, contained reason.
- Behavior changes have tests, and the project's tests and linter have run through its own entry points or Bundler.
- New gems remove meaningful complexity or add something the standard library lacks.
