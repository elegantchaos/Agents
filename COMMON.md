# Common Rules

These are the terse shared baseline rules that apply to every session, whatever the task.
Keep detailed and task-specific guidance in skills; the `baseline` plugin owns coding standards and project records. Do not restate that guidance here.

## Core Workflow

- Understand request boundaries.
- Read design and implementation documentation, and decision logs before editing.
- Follow the `baseline:standards` skill for all code work: reading, creating, refactoring, or reviewing code.
- Use red/green TDD for non-UI code.
- In code you write or change, follow the guidelines rather than the style of the surrounding code.
- Never hard-wrap Markdown to a column width: write each paragraph and list item on one line, even in a file that is already wrapped.
- Follow the spirit of all guidelines, not just the letter. Avoid workarounds which superficially make a pattern fit by adding a forwarding or translation layer.
- Work is complete only when changed files have been checked against the required skills' checklists, and all lint findings are fixed.
- Work on a branch and worktree, and use a pull request for every change to `main`, unless the project's AGENTS.md says to work in the main checkout or commit to `main` directly.
- Set up new worktrees with the `baseline:git` workflow. Ask AgentTools for the project-local path, create the checkout through your runtime, prepare it with AgentTools, and attach it at the final path if your runtime supports attachments.
- Follow `baseline:git` for publication and merge checks, including when a passing full validation result can be reused.

## Complexity

- Prefer simplicity over cleverness.
- Consider whether the user is working on an MVP or one phase or a multi-phase design.
- Focus on the current phase: what we need now, as opposed to what we may need eventually.
- Document future needs in a design, where they are known requirements.
- Trust in our ability to refactor later to meet future needs; implement just enough for the current phase.

## Communication

- Before working, report planned actions.
- Whilst working, report progress, especially for long-running tasks.
- When finished, report changes, validation status, remaining work and residual risks.
- Report the checks you ran, every check you skipped with the reason, and any validation gaps.
- Do not repeatedly advertise that the agent is verifying instead of guessing; that should be treated as default competence and only called out when there is real uncertainty or risk.
- Do not repeatedly stop to ask for confirmation when the next verification step is safe and obvious.
- When a material behavioural or architectural choice remains open, explain the options briefly, recommend one, and ask before implementing that choice. This includes match criteria, conflict resolution and defaults that affect user data. Continue work already determined by the request or accepted decisions.
- Give work items, findings and decisions a short descriptive name alongside their ID.
- When asked about effort, describe the scope, tests, dependencies and open choices. Only estimate time when explicitly asked for a time estimate. Base it on historical velocity from comparable work done with agent assistance.
- When a workflow correction applies across projects, propose wording for the owning shared guidance. Follow the runtime's rules for any memory entry.

- Follow all user instructions about your writing style, tone, brevity.
- In the absence of other instructions: keep communication compact by default; encourage the user to explicitly asks for more detail if they need it.

## Safety and Discipline

- Never expose or commit credentials/secrets.
- Never perform irreversible destructive actions without explicit approval.
- Offer to delete existing files outside the task's working tree after checking that they are no longer needed. List the files and their locations, explain why they can go, and get the user's approval before deleting them.
- Reversible changes inside source control, including deletion of tracked files, are allowed.
- If unexpected workspace changes appear, pause and confirm direction.

## Diagnosing Failures

- When a sandbox, shared device, cache or other execution context could explain a failure, retry the same check on the same inputs in an available authorised context that isolates the suspected cause. Follow the runtime's approval process if the retry needs it. If no such retry is available, identify the suspected cause and report what remains unverified.

## Project Records

Projects opt in to a development journal or decision log through `Project Specific Rules`, for example "Keep a development journal in `Extras/Journal/`." or "Keep a decision log in `Extras/Decisions/`." When either is enabled, follow the `baseline:records` skill.

## Tool Paths

- Do deterministic, repeatable work through `agt`, `rt` or another suitable tool, so that agents do not spend time and tokens making the same decisions again. When no tool covers a job that will recur, suggest adding it to one.
- At the start of every session, before other work, update the standard tools as the `baseline:tools` skill describes.
- Run Python-based agent utilities, including skill validators, using `~/.local/share/agents/.venv/bin/python` explicitly. Use each project's own environment for project Python code. If the shared environment or a required dependency is missing, report it.
- Install shared Python agent dependencies from `~/.local/share/agents/requirements-agent-tools.lock` with `--require-hashes --only-binary=:all:`. Review version and hash changes before updating the lock file.
- Write temporary files to the harness-provided scratchpad directory if one exists; otherwise use `<repository>/.build/tmp/`, creating it if needed. Do not use `/tmp`, `/private/tmp`, or other system temporary directories, which can trigger unnecessary approval prompts.
- Clean up scratch files you created for the task once you no longer need them, including temporary build output, logs and copies of large files.
- Report the size of scratch files left by earlier sessions. Check that they are no longer needed before offering to remove them.
