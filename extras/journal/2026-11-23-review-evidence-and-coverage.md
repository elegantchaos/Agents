# Review Evidence And Coverage

The [shared review skill](../../plugins/baseline/skills/review/SKILL.md) now requires correctness findings to explain what triggers the defect, what happens, and why the impact warrants the assigned severity. The [Codex review rubric](https://github.com/openai/codex/blob/main/codex-rs/prompts/templates/review/rubric.md) informed that wording. [Claude Code's verification pass](https://code.claude.com/docs/en/code-review) informed the guidance for an optional second reviewer. The main reviewer checks and deduplicates those findings before assigning severity and issuing a verdict.

The original draft proposed reading references according to their relevance. During integration on 10 December, the review skill kept the stronger rule already on `main`: read all applicable skills and all their references in every review mode. Missing reading or checklist coverage makes the review incomplete and blocks a verdict.

Both baseline manifests advance to 0.8.43 for distribution through the shared installation workflow. The comparison used published workflows and the Codex rubric. Comparative review performance remains unmeasured.

## 10 December Checklist Follow-Up

Sam flagged wording that could make an incomplete coverage report look like a normal way to finish a review. [Agents PR #67](https://github.com/elegantchaos/Agents/pull/67) puts the reading and file-check requirements directly in the checklist. Skill Coverage sends reviewers back to finish missing work and reserves incomplete reporting for a blocker they cannot resolve. Both baseline manifests advance to 0.8.44. [RQ1](../work/RQ1%20Review%20Quality%20Evaluation.md) tracks behavioural evaluation of the revised gate.
