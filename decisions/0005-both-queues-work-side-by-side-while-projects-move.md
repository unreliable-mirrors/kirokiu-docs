# 0005. Both queues work side by side while projects move

- **Status:** Accepted
- **Date:** 2027-01-01

## Context
Projects can't all move on one day, and older worktrees keep their older scripts. Two queues that don't know of each other would be worse than one.

## Options considered
- **All at once:** every branch in every project has to be changed together.
- **Kirokiu takes the old lock files too, for now.**

## Decision
With `bridge` on, kirokiu also takes the older queue's files, by its newest rules. It is off by default, as nobody else needs it, and `kirokiu setup` offers it if the folder is there.

## Consequences
- Projects move one at a time, without a bad day.
- Until the last one has moved, no more runs go at once than before.
