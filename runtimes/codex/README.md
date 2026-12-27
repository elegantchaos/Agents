# Shared `.codex` Baseline

Canonical, shareable subset of `~/.codex`.

## Contents

- `config.toml.template` (sanitized from `~/.codex/config.toml`)
- `rules/*.rules` (copied into `~/.codex/rules` by `agt rules sync`)

We do not track `default.rules` or other files in `~/.codex` - they are ephemeral, tied to the local machine, and/or contain secrets.

## Update Procedure

- Pull this project from git to ensure we have the latest changes
- Examine `~/.codex` and suggest updates to the config file (in both directions)
- Run `agt rules status` before synchronization to identify drift and runtime-only rules
- Promote reusable entries from `~/.codex/rules/default.rules` into the appropriate shared rule file
- Run `agt rules sync` to replace shared runtime rules with generated regular copies
- Keep `config.toml.template` sanitized: remove machine-local paths and trust mappings
- Keep rules and skills sanitized and portable: avoid absolute paths or other machine-specific entries
- Suggest other improvements we could make to Codex-related files and features
- Offer to commit and push changes to git

## Public Skill Repositories

Our skills live in the plugins under `../../plugins/`. The [main README](../../README.md#shared-skills) says how to include one that is maintained independently.

This repository stores:

- shared skills, in the plugins under `../../plugins/`
- the refresh workflow in the `baseline` plugin (`../../plugins/baseline/skills/refresh/`)

The `agt` command-line tool comes from AgentTools. [First Use](../../README.md#first-use) says how to install it.

### Common Paths

The following paths are ok to use, as they will exist on all machines:

- ~/.codex
- ~/.claude
- ~/.local/share/agents
- ~/Developer/Projects
- ~/Developer/Websites
