---
name: language
description: Applies general JavaScript and TypeScript guidance outside framework-specific specialist skills. Use when reading, writing, or reviewing JavaScript or TypeScript code that needs baseline module, runtime, async, state, or tooling guidance.
---

# JavaScript

Use this skill for baseline JavaScript and TypeScript guidance that sits below framework-specific specialist skills.
It covers language choice, module boundaries, runtime expectations, async behavior, state management, dependencies, and validation.

## Required References

Read these before writing, changing, or reviewing JavaScript or TypeScript code:

- `references/toolchain.md`: when to use TypeScript, runtime assumptions, and baseline platform expectations.
- `references/organization.md`: module boundaries, explicit data flow, and state ownership.
- `references/async-and-state.md`: promises, async behavior, input validation, and runtime failures.
- `references/tooling-and-validation.md`: dependencies, scripts, build setup, and validation expectations.

## Further References

Read these when the task touches their topic:

- `references/sources.md`: primary JavaScript, TypeScript, and runtime sources, for technical decisions that depend on external references, runtime semantics, or platform APIs.

If framework-specific behavior is central to the task, treat the relevant specialist skill or project guidance as the source of truth and use this skill only for residual baseline JavaScript or TypeScript questions. If source selection, policy guidance, or general engineering tradeoffs are central to the task, pair this skill with `baseline:standards`.

## Checklist

Check every changed JavaScript or TypeScript file before reporting work complete:

- New code is TypeScript wherever the project's build can compile it. The only new JavaScript files there are ones that a runtime or tool loads directly as JavaScript, such as a build hook. Where the existing build cannot compile TypeScript, new code is JavaScript, and the build is unchanged unless the task requires it.
- Each module's runtime, such as browser, Node, edge or worker, is clear from its design.
- No hidden mutable global state. Domain logic is separate from framework, CLI and browser startup code.
- Every promise is awaited, returned or has its failure handled.
- External input is validated where it enters the code.
- Retries, timers and side effects are easy to observe.
- New dependencies have a clear need, and the project's existing package manager and tooling are unchanged unless the task requires it.
- Relevant tests, lint and type checks have run. Anything skipped is reported with the reason.
