---
name: language
description: Applies general Python guidance outside framework-specific specialist skills. Use when reading, writing, or reviewing Python code that needs baseline readability, typing, module-structure, exception-handling, or environment guidance.
---

# Python

Use this skill for baseline Python guidance that sits below framework-specific specialist skills.
It covers readability, typing, module structure, exception handling, environments, and validation.

## Required References

Read these before writing, changing, or reviewing Python code:

- `references/language.md`: readability, typing, and baseline Python coding expectations.
- `references/structure.md`: modules, scripts, and docstring guidance.
- `references/exceptions.md`: exception handling and localized side effects.
- `references/environments-and-validation.md`: dependencies, environment conventions, and validation expectations.

## Further References

Read these when the task touches their topic:

- `references/sources.md`: primary Python language, packaging, and standard-library sources, for technical decisions that depend on external references, standard-library behavior, packaging rules, or language evolution.

If framework-specific behavior is central to the task, treat the relevant specialist skill or project guidance as the source of truth and use this skill only for residual baseline Python questions. If source selection, policy guidance, or general engineering tradeoffs are central to the task, pair this skill with `baseline:standards`.

## Checklist

Check every changed Python file before reporting work complete:

- Public functions and non-trivial internal APIs have type hints.
- Reusable logic lives in modules, and scripts are thin wrappers around it.
- Docstrings explain behavior that names and types do not make obvious.
- Exceptions are caught narrowly. Nothing swallows a broad exception.
- Side effects are obvious and localized, and failure behavior is explicit at module and API boundaries.
- New dependencies are justified and follow the project's pinning convention.
- Relevant tests, lint and type checks have run in the project's own environment. Anything skipped is reported with its likely impact.
