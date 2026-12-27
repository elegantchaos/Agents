# Toolchain and Packaging Expectations

Use this file when deciding which Ruby and packaging conventions should apply.

- Prefer the project's configured Ruby version. For new work, target a current supported Ruby release rather than preserving legacy compatibility without a concrete requirement.
- Keep the Ruby version declared in the project's existing source of truth such as `.ruby-version`, `.tool-versions`, `mise.toml`, `Gemfile`, or CI config. Do not invent parallel version declarations unless the repo already uses them intentionally.
- Use Bundler for dependency resolution and command execution. Prefer `bundle exec` for project commands unless the repo exposes checked-in binstubs or a higher-level task runner.
- Keep runtime gem dependencies in the gemspec for libraries. Use the `Gemfile` for app dependencies and local development/test tooling.
- Commit `Gemfile.lock` for applications. For libraries, follow the repo's existing policy so you do not lock downstream consumers accidentally.
- Prefer standard library features before adding gems for small helpers, especially for JSON, URI handling, temp files, option parsing, and simple HTTP use cases where the existing stack already has an answer.
- Keep entry points thin: `bin/` for executables, `lib/` for reusable code, and explicit requires near the load boundary instead of runtime autoload tricks.
