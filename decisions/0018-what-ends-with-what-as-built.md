# 0018. What ends with what, as built

- **Status:** Accepted
- **Date:** 2027-01-01
- **Amends:** 0012

## Context
Trying out everything for version 0.1 (unreliable-mirrors/kirokiu#10) showed three places where something didn't end, or ended in a way that depended on chance:

- A launcher ended by force left `kirokiu` and its command running on macOS and Linux. On Windows both ended with it.
- A `hold` whose caller was killed counted as `passed` or as `stopped`: as whichever was seen first, the closed input or the look every 500 ms.
- A service whose folder was deleted went on for ever. It kept the port, and no command could find it.

## Options considered
- **The launcher watches over `kirokiu`:** it can't, once it is ended by force.
- **The launcher becomes `kirokiu`:** then there is nothing left to end but the run itself. Windows has no such thing, and doesn't need it.
- **A `hold` always counts as stopped when its caller ends:** the closed input can still be seen first, as that looks the same as letting go.
- **A `hold` waits a moment for its input to close:** mostly it closes together with the caller.

## Decision
1. **On macOS and Linux the launcher becomes `kirokiu`** (`process.execve`). On CI and on Windows it starts the program as before.
2. **If the caller of a `hold` ends while it has the turn, the `hold` waits up to 2 s for its input to close.** Then it has let go, and counts as passed. Otherwise it was stopped. One that still waits for its turn gives its place back at once.
3. **A service ends if its `service.json` is gone.** The runs go on, and the next command starts a new one.

## Consequences
- Repos that have an earlier copy of the launcher need the new one.
- If somebody else keeps the input of a `hold` open, its turn is free up to 2 s later than before.
- Ending only `bun run` by force, which stands above the launcher, still leaves the run going on macOS and Linux. Ending the process group works.
