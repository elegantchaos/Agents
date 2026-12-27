# Language Plugins

The JavaScript, Python and Ruby skills moved out of their own repositories and into this one, as the plugins `javascript`, `python` and `ruby`. Each has one skill, so the names are `javascript:language`, `python:language` and `ruby:language`, matching `swift:language`. This finishes [LP1](../work/Done/LP1%20Language%20Skills%20As%20Plugins.md).

## Why Three Plugins

One plugin holding all three would need fewer manifests. `baseline:review` already reads every skill in the plugin for each language a project uses, so a plugin per language fits that rule, and a language can gain a second skill without renaming anything.

## What Moved

The skills came from their open pull requests, which add required references and a checklist to each. The first commit copies the text and changes only the skill names. The older repositories keep their history.

## Reviews

Those pull requests had been reviewed, and all seven findings are dealt with here. Sam prefers absolute rules, so where a review asked for softer wording, the rule stays firm and names its exception.

- **[JavaScript](https://github.com/elegantchaos/javascript-skill/blob/555c66d7d0ce25f915e33fbf45a3228fe8dea844/Extras/Reviews/2026-12-26-pr-1.md).** New code is TypeScript wherever the project's build can compile it, and the only exception there is a file that a runtime or tool loads directly as JavaScript. The reference used to say "prefer".
- **[Python](https://github.com/elegantchaos/python-skill/blob/45e835009f51cbc836fb7d8394f115f11eeb3ba8/Extras/Reviews/2026-12-26-pr-1.md).** Standard-library behaviour is again a reason to open the sources reference.
- **[Ruby](https://github.com/elegantchaos/ruby-skill/blob/4c9b27648497029c9f4d3632cb302766b51d0deb/Extras/Reviews/2026-12-26-pr-1.md).**
  - Collaborators that hold state, do I/O or vary between environments are always injected. Constants are for fixed values and stateless code.
  - A concept with a known set of fields is always a value object. Hashes are for mappings whose keys are data.
  - `StandardError` is rescued only at an operation's outermost boundary, which reports the error and ends the operation as failed. `Exception` is never rescued; the reference used to say "avoid".
  - Monkey-patching and dynamic methods have separate rules, and both are stricter than before.
  - A project with no linter can pass, and the gap is reported.
  - A new gem is checked against existing dependencies as well as the standard library.

The [review of this change](../reviews/PR-74.md) found four more, all fixed. The refresh instructions skipped the check for retired links once the last submodule had gone, which would have left the old skills loading beside the new ones. The JavaScript checklist allowed no language at all for a new module in a project that cannot build TypeScript. The Ruby checklist left out two conditions on its monkey-patching exception, and the Codex README said this repository holds `agt`.

## Maintenance

Nothing is left under `skills/`, so that folder no longer exists. A skill maintained elsewhere can still be added there as a submodule, and `baseline:refresh` describes those steps only for when there is one.

`agt` recognised this repository partly by its `skills/` folder. Since [AgentTools 4.8.1](https://github.com/elegantchaos/AgentTools/releases/tag/v4.8.1) it looks for `plugins/`, so each machine needs that release first. `agt skills link` does not remove links to skills that have gone, so `baseline:refresh` now checks for them on every pass.

Baseline plugin 0.11.1; the three new plugins start at 0.1.0.
