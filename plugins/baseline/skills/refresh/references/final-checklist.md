# Final Response Checklist

Include the sections for phases that were run.

## Global Pass

- shared agents repository update result
- shared plugin install or refresh result for each runtime, including any runtime skipped because its CLI was not on `PATH`
- submodule skills checked out, linked or audited, if there are any
- retired skill links removed from each skill folder, including `~/.agents/skills/`, or confirmation that there were none
- rules moved from `default.rules` into shared files
- rules removed from `default.rules` as redundant
- rules removed from `default.rules` as one-off or machine-specific
- sort and de-dup verification result
- runtime rule copy and generated-header verification result
- runtime rule drift or runtime-only files found before synchronization
- any ambiguous rules that need user confirmation
- any suggested new shared rule files
- any risky broad approvals that deserve review
- any suggested or implemented improvements to workflows, scripts, skills, references, or principles
- the basis for those suggestions when they come from recent usage, repeated friction, source research, or newer platform guidance

## Research Phase

- research questions investigated
- sources used
- additions, revisions, or leave-as-is decisions
- research intentionally skipped and why

## Local Project Pass

- files changed
- modules included and excluded
- evidence used for stack detection
- skills referenced from the combined `Standard Rules` section
- shared content location used, local or GitHub fallback, and any required guidance that could not be accessed
- unresolved local-vs-shared guidance conflicts
- any intentional repository overrides to referenced skills or shared guides
- confirmation that the output matches the canonical template verbatim after substituting project rules and skill bullets
- confirmation that existing project rules were preserved, any structural migration relocated policy prose and record opt-ins without changing their wording or meaning, and additive skills use broad domain scope and "Also use" wording
- legacy `Skills` section merged, restated baseline rules removed, and genuine repository policy retained in `Project Specific Rules`
- any `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` found, and what the user decided
- decision log adoption and the separate backfill choice, with any decisions recorded and candidates deferred
