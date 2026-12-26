# Errors and Concurrency

Use this file when designing error handling, cleanup, or concurrent execution.

- Use exceptions for exceptional conditions, not for routine control flow.
- Raise specific exception classes when callers can recover differently. Avoid opaque `RuntimeError` messages when a dedicated domain error communicates intent better.
- Rescue at boundaries where the code can add context, translate the failure, retry safely, or produce a user-facing response. Do not rescue broadly and continue silently.
- Prefer `rescue StandardError` only when you have a clear boundary-level reason. Avoid rescuing `Exception`.
- Keep `begin` blocks tight so the rescue covers the smallest meaningful unit of work.
- Use `ensure` for cleanup that must happen even when an exception is raised.
- Validate external input near the boundary and normalize it before it reaches deeper domain code.
- When concurrency matters, start with the simplest model that matches the runtime and workload. Prefer explicit ownership and message passing over shared mutable state.
- Use threads, fibers, async schedulers, or ractors only when the project already adopts them or the performance model clearly justifies the extra complexity.
