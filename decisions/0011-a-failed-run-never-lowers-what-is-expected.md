# 0011. A failed run never lowers what is expected

- **Status:** Accepted
- **Date:** 2027-01-01
- **Amends:** 0003, 0006

## Context
As built in unreliable-mirrors/kirokiu#7. The first design took memory and processors from the last 10 runs, failed ones too, "as they show at least what it needed". But a few runs in a row that fail at once, as the code doesn't compile, then push the real ones out of those 10. The sort looks tiny, and when the code works again a heavy run starts where there is no room for it. ADR 0006 also left open which memory is free on macOS.

## Options considered
For failed runs:
- **Count them like the others:** a heavy sort looks small after a few quick failures.
- **Leave them out:** a run that fails for using too much memory would teach nothing.
- **Let them only raise what is expected.**

For free memory on macOS:
- **Free and inactive pages:** simple, but counts memory of programs as free.
- **Free pages, files and purgeable ones:** counts some pages twice.
- **All but what programs have for themselves, what the system holds and what is compressed,** as the Activity Monitor has it.

## Decision
- **Memory and processors** are taken from the last 10 runs that passed, and from the last 10 of all, and the higher one counts. So are those of stopped and lost runs, but only for memory.
- **A sort is known after 3 runs that passed.** Until then it counts as an ordinary place at least.
- **A run that waits is expected anew** when one of its sort ends. One that runs keeps what it was granted.
- **On macOS** free memory is all but what programs have, what the system holds and what is compressed.
- **On Linux** a memory limit, as in a container, counts if it leaves less.

## Consequences
- A sort that always fails stays an ordinary place, or more.
- After one failed run that used much, the sort counts as heavy for 10 runs.
- On an Intel Mac the free memory followed what a program took almost exactly (679 of 700 MB), on an arm64 one only by half (368 of 700). It wasn't tried with memory really short.
- On macOS and Linux a run under 0.1 s has no known memory.
