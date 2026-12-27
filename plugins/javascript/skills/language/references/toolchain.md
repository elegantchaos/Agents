# Toolchain and Runtime Expectations

Use this file when deciding which language and runtime conventions should apply.

- Write new code in TypeScript wherever the project's build can compile it. The one exception there is a file that a runtime or tool loads directly as JavaScript, such as a build hook.
- Write new code in JavaScript where the existing build cannot compile TypeScript. Suggest adding TypeScript support as separate work.
- Keep runtime assumptions explicit: browser, Node, edge, worker, or mixed environments should be clear in module design.
- Follow the project's existing package manager, bundler, and compiler setup unless the task explicitly requires changing them.
