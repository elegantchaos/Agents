# Organization and Object Boundaries

Use this file when structuring Ruby files, modules, classes, and responsibilities.

- Prefer plain objects with narrow responsibilities over deep inheritance trees or callback-heavy base classes.
- Use modules primarily for namespacing and small, well-justified shared behavior. Favor composition and injected collaborators over mixins that hide dependencies.
- Keep public APIs small and intention-revealing. Ruby is dynamic, so method names and object boundaries do more work than type declarations.
- Model domain concepts explicitly. Small value objects are usually better than passing loose hashes between layers; use `Data` or `Struct` when the project version and design make that a good fit.
- Keep mutation local and visible. Methods that change receiver state or cause side effects should be easy to identify and isolated from pure query methods.
- Prefer explicit dependency injection through initializer or keyword arguments over reaching into global state, constants, or framework singletons.
- Organize files so constant names match paths and namespaces. Avoid clever load-path magic that makes requires hard to follow.
- Keep scripts and CLI commands as orchestration layers around reusable objects instead of burying business logic in `Rakefile`, shell wrappers, or executable files.
