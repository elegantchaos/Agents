# Global Pass

Use the global pass before refreshing a project `AGENTS.md`.
It updates and verifies the shared agents infrastructure itself.

## Scope

- Shared agents repository lives at `~/.local/share/agents`.
- Shared canonical rules live in `~/.local/share/agents/runtimes/codex/rules/*.rules`.
- Shared canonical baseline guidance lives in `~/.local/share/agents/COMMON.md`.
- Our skills live in the plugins. A skill maintained independently can be a submodule under `~/.local/share/agents/skills/`, and that folder exists only while there is one. Skip the steps for submodule skills when there are none. Always check for retired links, because they outlive the last submodule.
- The `agt` command-line tool manages plugins, submodule skills and rules. `baseline:tools` says how to install and update it.
- Local runtime rules live in `<codex-home>/rules/*.rules`.
- Links to submodule skills live under `~/.codex/skills/` and `~/.claude/skills/`. Codex also loads skills from `~/.agents/skills/`, where links made by earlier versions of `agt` can remain.
- Shared plugins live under `~/.local/share/agents/plugins/`, listed in `.claude-plugin/marketplace.json` (Claude Code) and `.agents/plugins/marketplace.json` (Codex). Claude Code loads them in place, and does not run the versioned copies it keeps under `~/.claude/plugins/cache`. Codex runs from a cached copy that must be refreshed after changes.
- Runtime `default.rules` is a catch-all and should stay small. It may be empty and must not be stored in the shared repository.

## Path Conventions

- Use raw home-relative `~/...` paths when referring to canonical shared resources under `~/.local/share/agents/`.
- Do not use absolute machine-specific paths such as `/Users/<name>/...` or `/home/<name>/...` in shared guidance, skills, rules, or maintenance docs.
- Do not rely on the current working directory to resolve canonical shared resources.
- Keep one canonical path form per resource family to avoid multiple resolution models.
- When editing shared docs, skills, or rules, update stale path references in the same change.
- If a workflow depends on a standard installation location, state that location explicitly.

## Decision Rules

Promote a rule into a shared `*.rules` file when all of the following are true:

- it authorizes a reusable command family rather than a one-off task
- it is not tied to a specific repository, branch, PR, issue, URL, path, or local history
- it would still make sense on another machine or in another repository using the same tool

Keep or leave a rule in `default.rules` only when it is genuinely not general enough for a shared file and is not safe to discard.

Remove a rule entirely when it is:

- already covered by an existing shared prefix
- tied to absolute machine paths or hardcoded working directories
- specific to one repository, PR, issue, release, URL, search query, JSON filter, or shell body
- a one-off cleanup, recovery, polling, or migration command that does not represent a reusable approval

## Rule Classification

Classify reusable rules by command family:

- `git ...` -> `git.rules`
- `gh ...` -> `github.rules`
- `swift ...` -> `swift.rules`
- `xcodebuild ...` and related Apple build or simulator inspection commands -> `xcode.rules`
- reusable tool wrappers and shared helper CLIs -> `tools.rules`
- non-destructive shell helpers and simple polling helpers -> `misc.rules`

If a command family appears repeatedly and does not fit an existing file cleanly, suggest a new shared rule file rather than stuffing unrelated rules into `default.rules`.

## Workflow

1. Update the shared agents repository.
   - Inspect current git status before pulling.
   - If the shared repository has local changes, do not overwrite them.
   - Pull the configured upstream when safe or when explicitly requested.
   - Report if the repository could not be updated.
2. Refresh the plugins, submodule skills and runtime links from the shared agents repository root.
   - Run `agt refresh`. It checks out and links any submodule skills, runs `agt sandbox configure`, and installs or refreshes every shared plugin in each runtime. It is idempotent. It finds `claude` and `codex` on `PATH` or in their usual install locations, including the copies bundled with the Claude and ChatGPT apps, and skips a runtime it cannot find; report the skip.
   - When there are submodule skills, run `agt skills status`, and run `agt skills audit --all` for publication readiness, major edits, or explicit audit requests.
   - Remove retired skill links on every pass, even when there are no submodule skills. `agt skills link` leaves them in place, and a link left behind loads the old skill alongside its replacement. List every link into the submodule folder. `find` reports any of the three folders that does not exist, which is fine:

     ```bash
     find ~/.codex/skills ~/.claude/skills ~/.agents/skills -maxdepth 1 -type l -lname "$HOME/.local/share/agents/skills/*"
     ```

     A link is retired when `.gitmodules` does not list the checkout it points at, whether or not that checkout still exists. Remove only retired links. Leave links to current submodules, links to anywhere else and real folders alone. Report each link removed.
   - Before removing a retired checkout, check it for uncommitted or unpushed work and preserve any that you find.
   - If the user asked to advance skills to latest upstream commits, fetch/pull each relevant submodule safely, validate, and update the parent repository's submodule pointers.
   - Otherwise, sync to the revisions recorded by the parent repository and report any upstream drift from status.
3. Inspect runtime rule drift before overwriting it.
   - Run `agt rules status`.
   - Read shared `~/.local/share/agents/runtimes/codex/rules/*.rules`.
   - Read `<codex-home>/rules/default.rules` and any other runtime-only or divergent `*.rules` files reported by status.
   - Treat shared files as canonical; pull back a useful manual runtime edit only by explicitly applying it to the appropriate shared file before synchronization.
4. Classify each entry in runtime `default.rules`.
   - promote reusable entries into the correct shared rule file
   - remove entries already covered by shared prefixes
   - remove clearly one-off or machine-specific entries
   - keep only genuine leftovers
5. Sort each shared rule file lexicographically and remove duplicates within and across shared files.
6. Rewrite runtime `default.rules` with only the remaining leftovers. If none remain, leave it empty.
7. Synchronize and verify runtime rule copies.
   - Run `agt rules sync`.
   - Run `agt rules status`.
   - Confirm each shared runtime rule is a regular file with the generated maintenance warning.
   - Confirm runtime `default.rules` remains runtime-only and is not created in the shared repository.
8. Review the shared agents repository for worthwhile improvements to:
   - workflows and maintenance procedures
   - shared scripts and automation helpers
   - skills and skill boundaries
   - shared principles and baseline guidance
   - the markdown files at the top level of `~/.local/share/agents/`, especially `COMMON.md`
9. Base those suggestions on:

- current industry practice and established engineering guidance
- observed user behavior and repeated requests
- common patterns in code and repositories the user has been working with recently
- new language, tooling, framework, or platform features
- recurring friction seen in prior rule approvals, scripts, or skill usage

10. Verify the resulting shared files, runtime copies, final `default.rules` state, installed plugin versions, and any concrete repo changes you make.

## Verification

For Python-based skill/plugin checks, follow `COMMON.md`'s shared Python utility
rule: invoke `~/.local/share/agents/.venv/bin/python` explicitly, including from
worktrees. The worktree's tool-version selection or system Python is not a
substitute for that environment. Report a missing environment or dependency;
keep dependency setup and version policy in the shared rule and root README.

Check all of the following before finishing:

- shared agents repository update status is known
- each runtime has every shared plugin at the version in this repository
- any submodule skills are at the intended revisions, with links that match their names
- `~/.codex/skills/`, `~/.claude/skills/` and `~/.agents/skills/` were checked for retired links, and none remain, including links whose checkout has gone
- no duplicate entries remain within or across shared rule files
- each shared rule file has a corresponding generated regular runtime copy
- no shared rules file is named `default.rules`
- `default.rules` contains no entries already covered by shared prefixes
- `default.rules` contains no obviously machine-specific or one-off entries
- any suggested workflow or guidance changes are tied to concrete evidence or current best practice, not generic preference
