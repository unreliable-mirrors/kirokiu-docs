# 0016. The service keeps the computer awake

- **Status:** Accepted
- **Date:** 2027-01-01
- **Amends:** 0003, 0011

## Context
As built in unreliable-mirrors/kirokiu#16. A computer that nobody touches goes to sleep by itself, also in the middle of a run. The run stands still then, and its time counts as work.

## Options considered
**Who asks the system:**
- **Each runner:** the request ends with its run, but it costs time at each start, and there is one for each run.
- **The service:** it knows all runs, and sees when a runner was killed.

**How on Linux:**
- **A lock on `sleep`:** it would also stop a person who chooses to sleep.
- **A lock on `idle`:** only where logind decides about sleep.
- **The programs of GNOME and KDE:** not tried.

**How to notice that the computer slept after all:**
- **Two clocks of the system that differ:** it couldn't be confirmed for Windows' Modern Standby.
- **The service's own silence:** it looks every 2 s, so a long gap tells it.

## Decision
- **The service asks while something runs,** at its look every 2 s: a power request on Windows, an IOKit assertion on macOS, `systemd-inhibit --what=idle` on Linux. The request ends with the service, however that ends.
- **Not with less than 20% of battery** when not plugged in. This is looked at every 30 s.
- **A run into which a silence of over 60 s falls** counts for memory only. It teaches neither time nor processors.
- **`keepAwake` in `config.json`** turns it off, and `doctor` says whether it works.

## Consequences
- A run starts no later. For up to 2 s after its start the computer isn't kept awake yet.
- A laptop with Modern Standby on battery gets only 5 minutes more from Windows, by its documentation.
- GNOME and KDE may still suspend the computer. `doctor` and the README say so.
- Nobody asks while no service runs.
- The database has schema 2, so an older kirokiu refuses it.
- No computer was put to sleep to try this. The request was seen in each system's own list, and sleep was made up with a moved clock.
