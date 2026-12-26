# Cross-Project Review

Sam was concerned that reviews with a narrow scope miss larger problems: a package whose public API is the wrong shape, code that duplicates another package, and work common to several projects that belongs in a shared one.

## What Changed

- **Before coding.** A new `baseline:standards` reference, `shared-code.md`, says where to look for code that another project already has. It also says how to judge what turns up. Duplication can have a good reason, such as one project trying something that was later generalised, so the reference asks how each copy came about before recommending anything.
- **In diff and full reviews.** Duplication checks include our shared packages when the job is one that another project could need, and new or changed public API is judged from its callers' side.
- **Cross-project review.** A new mode of `baseline:review`, run only when the user asks. It compares several projects and the packages they share, and gives no verdict on whether any of them is ready.
- **Reminder.** A previous-week summary says when the last cross-project review was.

## First Review

The draft rules were tried on 26 December on Stack, Bookish and two other private projects, with the shared packages they use. The report covers private code, so it is not in this repository. It has 11 findings and lists eight matches that should stay separate.

The trial changed the rules:

- `gh search code` left out a repository that contains the search term, without saying so. The rules now require a checkout or clone before concluding that something does not exist.
- Searching for system API calls found matches that type names hid. One matching type name turned out to cover two different jobs.
- Projects were using package commits that had never reached the package's main branch, so other projects did not get those fixes. The method now compares revisions with the default branch.
- Some findings were already being worked on in open pull requests opened the day before. The preparation now lists them.
- One package did not compile for a platform that its likely adopter ships on, and another would have changed how released data is stored. The rules now ask for both checks before recommending adoption.
- One package still contained settings that belong to the project it was generalised from. The method now looks for such leftovers.
- An open work item planned something that a shared package already provides. The method now looks for these too.

## Corrected In Review

- `gh repo list` returned 30 of 265 repositories without a limit, and does not say that it stopped. The rules now give a limit.
- A commit missing from a package's default branch does not prove that the fix is missing, because a rebase changes its ID. The method now compares the code.
- Reviews of public packages now read private callers, so the review skill says how to report a problem that only private code shows.

## Not Done

- No project or package has been changed, and no work items have been created from the report.
- The checks added to ordinary reviews have not been tried.
- The apps were not run. Most findings come from reading the code.
