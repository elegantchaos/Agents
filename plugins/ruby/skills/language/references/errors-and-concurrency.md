# Errors and Concurrency

Use this file when designing error handling, cleanup, or concurrent execution.

- Use exceptions for exceptional conditions, not for routine control flow.
- Raise specific exception classes when callers can recover differently. Avoid opaque `RuntimeError` messages when a dedicated domain error communicates intent better.
- Rescue at boundaries where the code can add context, translate the failure, retry safely, or produce a user-facing response. Do not rescue broadly and continue silently.
- Rescue `StandardError` only at the outermost boundary of an operation, such as a command's entry point, a request handler or a job runner. Report the error with its context, then end that operation as failed: a command exits with a failure status, and a job is marked failed. A bare `rescue` catches `StandardError`, so the same rule applies to it.
- Never rescue `Exception`. It also catches `SystemExit`, signals and running out of memory.
- Keep `begin` blocks tight so the rescue covers the smallest meaningful unit of work.
- Use `ensure` for cleanup that must happen even when an exception is raised.
- Validate external input near the boundary and normalize it before it reaches deeper domain code.
- When concurrency matters, start with the simplest model that matches the runtime and workload. Prefer explicit ownership and message passing over shared mutable state.
- Use threads, fibers, async schedulers, or ractors only when the project already adopts them or the performance model clearly justifies the extra complexity.
