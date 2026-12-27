# LP1: Language Skills As Plugins

- **Depends on:** nothing
- **Sources:** [Decision log](../../journal/2026-11-05-decision-log.md), [Decision 0002](../../decisions/0002-language-skills-and-plugins.md), [Shared skills](../../../README.md#shared-skills)

## Finish Condition

The JavaScript, Python and Ruby skills are packaged as language plugins, installed by `agt refresh` in both runtimes, and the README and any affected decision describe the new arrangement.

## Notes

The skills were submodules, maintained in their own repositories. Decision 0002 allows that arrangement without requiring it, so it did not need to change.

## Outcome

The `javascript`, `python` and `ruby` plugins each hold one `language` skill, and `agt refresh` installs them in both runtimes. The submodules are gone, and the README describes the new arrangement. The [journal entry](../../journal/2026-12-26-language-plugins.md) has the evidence.
