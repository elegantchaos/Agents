# Leftover Skill Links

A check for old links after a routine refresh found 15 dead ones in `~/.agents/skills/` on one machine. All of them pointed at skill submodules that this repository no longer has. The refresh guidance had missed them because it only looked in `~/.codex/skills/` and `~/.claude/skills/`.

Codex still loads personal skills from `~/.agents/skills/`. These links were dead, so they loaded nothing. A link whose checkout had survived would have loaded an old skill alongside its replacement.

- `baseline:refresh` now checks all three folders for retired links, in the command, the verification list and the final report.
- The 15 links are gone. The second machine had none.

Early versions of `agt` made the links. It stopped using `~/.agents/skills/` in September, so nothing of ours should put links there again.

Baseline plugin 0.11.3.
