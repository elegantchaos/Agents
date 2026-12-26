# Language Plugins

The JavaScript, Python and Ruby skills moved out of their own repositories and into this one, as the plugins `javascript`, `python` and `ruby`. Each has one skill, so the names are `javascript:language`, `python:language` and `ruby:language`, matching `swift:language`. This finishes [LP1](../work/Done/LP1%20Language%20Skills%20As%20Plugins.md).

## Why Three Plugins

One plugin holding all three would need fewer manifests. `baseline:review` already reads every skill in the plugin for each language a project uses, so a plugin per language fits that rule, and a language can gain a second skill without renaming anything.

## What Moved

The skills came from their open pull requests, which add required references and a checklist to each. The first commit copies the text and changes only the skill names. The older repositories keep their history.

## Reviews

Those pull requests had been reviewed, and all seven findings are dealt with here. Sam prefers absolute rules, so where a review asked for softer wording, the rule stays firm and names its exception.

- **[JavaScript](https://github.com/elegantchaos/javascript-skill/blob/555c66d7d0ce25f915e33fbf45a3228fe8dea844/Extras/Reviews/2026-12-26-pr-1.md).** New code is TypeScript wherever the project compiles it. Only a file that a runtime or tool loads directly as JavaScript stays JavaScript. The reference used to say "prefer".
- **[Python](https://github.com/elegantchaos/python-skill/blob/45e835009f51cbc836fb7d8394f115f11eeb3ba8/Extras/Reviews/2026-12-26-pr-1.md).** Standard-library behaviour is again a reason to open the sources reference.
- **[Ruby](https://github.com/elegantchaos/ruby-skill/blob/4c9b27648497029c9f4d3632cb302766b51d0deb/Extras/Reviews/2026-12-26-pr-1.md).**
  - Collaborators that hold state, do I/O or vary between environments are always injected. Constants are for fixed values and stateless code.
  - A concept with a known set of fields is always a value object. Hashes are for mappings whose keys are data.
  - `StandardError` is rescued only at an operation's outermost boundary, which reports the error and ends the operation as failed. `Exception` is never rescued; the reference used to say "avoid".
  - Monkey-patching and dynamic methods have separate rules, and both are stricter than before.
  - A project with no linter can pass, and the gap is reported.
  - A new gem is checked against existing dependencies as well as the standard library.

## Maintenance

Nothing is left under `skills/`, so that folder no longer exists. A skill maintained elsewhere can still be added there as a submodule, and `baseline:refresh` describes those steps only for when there is one.

`agt` recognised this repository partly by its `skills/` folder. [AgentTools PR 35](https://github.com/elegantchaos/AgentTools/pull/35) makes it look for `plugins/`, and has to be released first. `agt skills link` does not remove links to skills that have gone, so the old `javascript`, `python` and `ruby` links in `~/.claude/skills/` and `~/.codex/skills/` are removed by hand on each machine.

Baseline plugin 0.11.1; the three new plugins start at 0.1.0.
