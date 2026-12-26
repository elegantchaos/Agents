# Ruby Language Guidance

Use this file for idiomatic Ruby coding conventions that are not owned by a framework skill.

- Prefer expressive, readable Ruby over dense cleverness. Concise code is only an improvement when the intent stays obvious.
- Use blocks and `Enumerable` methods when they clarify the transformation. Do not force long chains when a small named method or loop is easier to read.
- Prefer `each_with_object`, `transform_values`, `filter_map`, and similar focused collection methods over hand-rolled accumulator patterns when they match the job directly.
- Use keyword arguments for methods with multiple optional inputs or when call-site clarity matters.
- Name predicates with `?`, dangerous or surprising mutators with `!` only when a safer non-bang counterpart exists or the API clearly forms a pair.
- Return early with guard clauses when they remove nesting and make the happy path obvious.
- Favor small methods that expose intent, but do not split logic so aggressively that readers need to jump across many trivial wrappers.
- Prefer symbols, immutable value objects, and dedicated objects over shape-shifting hashes or arrays with positional meaning.
- Use pattern matching when it makes branching on structure materially clearer. Avoid it when a simple `case`, predicate method, or polymorphic dispatch is easier to read.
- Never monkey-patch core or third-party classes. The one exception is adding to a well-contained extension point that the project already has, with the tradeoff written down.
- Use plain method definitions and explicit objects. Define methods dynamically only when that removes real duplication and the result remains easy to inspect, test, and debug.
