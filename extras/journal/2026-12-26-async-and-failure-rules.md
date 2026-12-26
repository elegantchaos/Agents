# Async And Failure Rules

Rules for three kinds of bug that past reviews keep finding. By finding title, about ten of the 45 or so most recent reports have a stale-result finding, about ten have a partial-failure finding, and one full review found a spinner that never ends in three places.

## The Rules

- **Stale results.** Work that can be replaced, cleared or torn down has an identity of its own, and checks after each `await` that it is still current. Work that nothing can supersede does not need this. Cancelling alone is not enough: in a test program, a cancelled slow search still overwrote the newer search's results.
- **Partial failure.** For every operation with several steps, work out what each failure leaves behind, do destructive steps last, and never record progress ahead of the work it covers. Durable storage is required only for data that is meant to persist.
- **Loading states.** Loading, loaded, stopped and failed are one value. No path leaves a spinner on screen, and a cancelled load shows no error.

Sam settled the scope of the first two on 26 December.

## Corrected In Review

- The draft let code compare the selected item's ID instead of a separate identity. Selecting A, then B, then A again defeats that, because the first request for A still matches.
- The draft example left its search running after its owner had gone.
- Both examples could show a cancellation as an error.

## Not Done

Whether the rules change agents' work has not been measured. Baseline plugin 0.10.0 and Swift plugin 0.15.0.
