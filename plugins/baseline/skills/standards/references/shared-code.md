# Shared Code

Our projects share code through packages with their own repositories. Use this file to find out whether a job is already done elsewhere, and to decide what to do when it is.

## When To Look

Look before writing code whose job another of our projects could also need, such as settings, logging, purchases, feedback, networking, caching, or an app's launch and status handling. Code that only makes sense in one project's domain needs no search.

## Where To Look

Work outwards, and stop when you find an owner for the job:

1. The packages the project already depends on, including ones that arrive through another package.
2. Our other projects, and the packages inside them. Local checkouts are directly under `~/Developer/Projects`.
3. The rest of our repositories, listed with `gh repo list <owner> --limit 1000`. Take the owner from the project's Git remote. Without a limit the command stops at 30 repositories and does not say so. If the list is as long as the limit, raise it. The list gives names and descriptions only, so it shows what to search and not what the code does. `gh search code --owner <owner>` can find a match, but it leaves repositories out without saying so, so an empty result proves nothing. Search a checkout or a clone before concluding that something does not exist, and say which repositories you searched.

Search for what the code has to do as well as what it might be called. Two implementations of the same job often share no type names, but they call the same system API, contact the same service or handle the same file format. Two tip jars both call `Product.products(for:)`, whatever their types are named.

A local checkout can be months behind or on an old branch. Fetch, then read the remote's default branch, for example with `git grep <pattern> origin/main` and `git show origin/main:<path>`. Do not switch branches or change files in another project to look at it.

For a likely owner, also look at its open pull requests and its other branches. The change you need may already be waiting there.

Keep the search in proportion. A few searches settle whether anything exists; read another project's code in depth only when a search finds a likely match.

## Judging What You Find

Two implementations of one job are not a fault in themselves. Find out how they came about, from the dates in Git, the journals and the decision logs, before recommending anything. Common histories are:

- **A trial that was generalised.** One project tried something, and a shared package was later built from what it learned. The original did its job. Ask whether the project still has a reason to keep it.
- **A different contract.** The two look alike but serve different needs. Leave them alone.
- **A gap in the shared package.** The project could not use the package as it stands, so it wrote its own version.
- **Not knowing.** Neither project knew about the other.

Then choose one outcome:

| Outcome | When |
| --- | --- |
| Adopt the shared package | It already covers what the project needs. |
| Change the shared package, then adopt it | It nearly fits, and the change would serve its other users too. |
| Extract a new package | At least two projects need the same job today, and one design can serve both. |
| Keep them separate | The contracts differ, or sharing would cost more than it saves. Record the reason where the next person will look. |

Before recommending that a project adopt a package, check that it can:

- The package builds for every platform the project ships on.
- It does everything the project's own version does that the project needs.
- Data that released versions have stored still loads, including anything part-finished, such as a purchase waiting to be recorded.

Do not extract a package for one user and a guess about a second. When a comment or work item says that code should move once another project needs it, check whether that has happened.

Adopting or extracting a package is usually a piece of work of its own. Finish the task in hand, and propose the move separately, unless building on the project's own version would make the move harder.

Some of our repositories are public and others private. Never put a private project's code, paths or details into anything public, including a package, commit, pull request, issue, report, work item or journal entry. Name a private project only where that repository already names it.
