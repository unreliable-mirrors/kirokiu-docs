# 0003. Runs start by what they really cost, and nobody waits for ever

- **Status:** Accepted
- **Date:** 2027-01-01

## Context
The older queue has fixed places of 4 logical processors and 6 GiB, whatever a run uses. It also stood still for an hour and a half once: a run that wanted all places waited behind one of two hours, and a free place stayed empty meanwhile.

## Options considered
- **Fixed places, more of them:** small runs fit better, but two big ones use up the memory.
- **Only the load right now:** a run that has just begun looks small, so too many start.
- **The expected cost from past runs, checked against what is free now.**

For the order: first come, first served lets one long run hold up many short ones. Shortest first lets long ones wait for ever.

## Decision
- A run starts when its expected processor use and peak memory fit. An unknown one counts as one old place.
- The order is `(waited + expected time) / expected time`: short ones first, and everyone rises.
- The one in front gets a reserved start, and others pass it only if they are expected to end before then.
- `--alone` and `--long` stay from the older queue, where they proved themselves.

## Consequences
- Small runs can go together, and a heavy one counts as what it is.
- Expectations can be wrong. The reservation never moves later because of those that passed, and the dashboard shows how good they are.
- The scheduler has to be a pure function, so that days of queueing can be simulated in a test.
