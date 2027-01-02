# 0024. The history is read in small pieces

- **Status:** Accepted
- **Date:** 2027-01-02
- **Amends:** 0001

## Context
As built in unreliable-mirrors/kirokiu#12. The history page works out its numbers from all runs, and runs are kept for ever. The service that reads them also gives out the turns, so a long look may not hold it up.

## Options considered
- **Sums in SQL:** quick, but then the page and `kirokiu stats` have two sets of rules for the same numbers.
- **A worker of its own:** holds nobody up, and is one more thing that starts, fails and needs memory.
- **Small pieces inside the service,** with the code of `stats`.

## Decision
**Small pieces.** The service reads 500 runs at a time and lets everything else go on after about 4 ms of work. It answers one question at a time, and drops one that nobody waits for any more. The database doesn't change.

## Consequences
- With 50,000 runs a question took at most 110 ms in the last measurement and about 250 ms in an earlier one, and held up the service for 11 ms at most.
- It grows with the number of runs.
- The page changes only when somebody looks again.
- Its filters are in the address, so names of projects and people get into the browser's own history.
- A run during which the computer slept counts for everything but running time. One that gave up waiting is counted apart.
