# Organization and Object Boundaries

Use this file when structuring Ruby files, modules, classes, and responsibilities.

- Prefer plain objects with narrow responsibilities over deep inheritance trees or callback-heavy base classes.
- Use modules primarily for namespacing and small, well-justified shared behavior. Favor composition and injected collaborators over mixins that hide dependencies.
- Keep public APIs small and intention-revealing. Ruby is dynamic, so method names and object boundaries do more work than type declarations.
- Model domain concepts explicitly. Give a concept with a known set of fields a small value object, using `Data` or `Struct` where the project's Ruby version supports it. Never pass it between layers as a loose hash. A hash is right for a mapping whose keys are data, such as counts by word.
- Keep mutation local and visible. Methods that change receiver state or cause side effects should be easy to identify and isolated from pure query methods.
- Inject every collaborator that holds state, does I/O or varies between environments, through initializer or keyword arguments. Never reach for one through global state, a constant or a framework singleton. Constants are for fixed values and stateless code.
- Organize files so constant names match paths and namespaces. Avoid clever load-path magic that makes requires hard to follow.
- Keep scripts and CLI commands as orchestration layers around reusable objects instead of burying business logic in `Rakefile`, shell wrappers, or executable files.
