# RQ1: Review Quality Evaluation

- **Status:** Planned
- **Depends on:** reviews made with baseline 0.8.34 or later
- **Sources:** [Review skill coverage](../journal/2026-11-12-review-skill-coverage.md), [Review decision coverage](../journal/2026-10-21-review-decision-coverage.md), [Review completion gate](../journal/2026-11-23-review-evidence-and-coverage.md#10-december-checklist-follow-up), [Agents #47](https://github.com/elegantchaos/Agents/pull/47)

## Finish Condition

At least three reviews made with baseline 0.8.34 or later are assessed against the review skill. Each gap found is either fixed in the skill or declined by Sam with a reason. The assessment checks that each review:

- names the skills it read and reports checklist deviations;
- leaves no applicable skill under Not Checked;
- reaches justified Codebase Effect conclusions about obsolete machinery, possible simplification and duplicated knowledge, instead of describing the change locally.

## Notes

Metadata and validator checks do not close this; it is a behavioural evaluation of real reviews. Bookish reviews are the likeliest evidence.

Use reviews made with baseline 0.8.44 or later to assess the revised completion gate. Check the review trace for full skill and reference reading and checklist checks of every in-scope file. When the reviewer finds a gap, check whether it goes back to complete the work. If a blocker persists, check that the report identifies the blocked work, marks the review incomplete, and withholds the verdict. Assess older reviews against the guidance they used.
