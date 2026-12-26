# Cross-Project Review

A cross-project review compares several of our projects and the packages they share. It looks for problems that no review of one project can show: the same job done in several projects, a shared package that some of them do not use, a shared package whose API does not suit its users, and code that should become a shared package.

Run one only when the user asks for it.

It does not review each project's code for correctness or readiness, and it gives no verdict on whether any project is ready. This file replaces Decision Coverage, Skill Coverage, the Process and Publish the Review. The evidence rules under Rules still apply. The `baseline:standards` skill's `references/shared-code.md` says how to search and how to judge duplication.

## Preparation

1. **Agree the scope.** Use the projects the user names. If they name none, propose the projects with commits in the last three months and wait for the user's answer. Include every shared package of ours that those projects use, and list our other packages as candidates.
2. **Read current code.** Fetch each repository and review its default branch, whatever the local checkout is on. Record the commit reviewed. Work from a separate copy when files need reading in bulk, and leave the user's checkouts as they are.
3. **Read the guidance.** Read `baseline:standards` with all its references, and the language skills that cover API and package design.
4. **Read each project's plans.** Read its `AGENTS.md`, its roadmap, its open work items and its decision index. Then read in full every decision record and journal entry that bears on a match you find. A duplicate may be deliberate, or its removal already planned.

## Method

1. **List what each project has.** For each project: its packages and targets with their sizes, which of our shared packages it uses and at which version, and the general-purpose jobs it does for itself. General-purpose means that another app could need the same thing. List jobs by what they do, not by type name.
2. **Find candidates.** Lay the lists side by side and look for:
   - **Same job, several projects.** Two or more projects each have their own version.
   - **Shared package not used.** A project does for itself what one of our packages does.
   - **Shared package that does not fit.** Its users wrap it, work around it, extend it in the same way, or ignore much of its API.
   - **Different versions.** Projects use versions of a shared package that differ in what they offer or how they are called.
   - **Different ways of doing one thing.** Projects handle the same concern by different conventions, with no reason found.
   - **Shared package with one user or none.** It may be new, unknown to the others, or not worth its own repository.
3. **Check each candidate.** Read both implementations in full, along with the code that calls them. Names that match prove nothing, and neither do names that differ. Establish how each came about.
4. **Judge it.** Choose an outcome from the table in `shared-code.md`. For a shared API, judge it from its callers' side: what a caller has to write, what it has to know, and what it has to work around.
5. **Rank what remains.** Put first the duplicates that have drifted apart in ways users can notice, or where a fix in one has not reached the other. Size alone is a weak reason to act.

## Report

Write for the two readers that Process step 5 of the review skill describes, and give each action an ID and the same finding form. Use this structure:

```markdown
# Cross-Project Review: <Projects>

The projects and shared packages with the commit reviewed for each, and the date.

## Summary

About 100 words: what is shared well, what is duplicated, and what is most worth doing.

## Decisions Needed

## Actions

| ID | Outcome | Projects | Job | Action |
| --- | --- | --- | --- | --- |

## Findings

Most valuable first. Name every project involved, how the duplication came about, and which project or package would own the result.

## Kept Separate

Matches that should stay as they are, each with its reason in a line, so that the next review does not raise them again.

## Map

A table of shared packages against projects, with versions, and the jobs each project does for itself.

## Not Checked

## Review Record
```

- Save the report where everyone who can read it may read about every project it names. When any of the projects is private, that means a private repository. Ask the user which one, unless they have already chosen.
- When the user accepts an action, record it as a work item in the project that will do the work, following that project's own rules.
- Record the review in the shared agents repository's journal, as an entry whose title begins "Cross-Project Review". That repository is public, so give only the date, the projects covered and what was learned about the review method.
