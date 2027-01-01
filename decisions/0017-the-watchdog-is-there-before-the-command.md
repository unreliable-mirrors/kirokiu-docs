# 0017. The watchdog is there before the command

- **Status:** Accepted
- **Date:** 2027-01-01
- **Amends:** 0006, 0009

## Context
As built in unreliable-mirrors/kirokiu#14. On macOS and Linux the watchdog was started after the command, as it had to know its group. A runner killed by force between the two left the command running: 336 of 3,724 times on macOS and 6 of 9,432 on Linux, if it was killed once the command was there.

On macOS that moment isn't only ours: a command can run for many milliseconds before its parent learns its id.

## Options considered
- **The watchdog first, and it is told the group after:** still 190 of 3,851 left on macOS. On Linux none of 7,661, but 886 of 5,080 if the runner was killed at a random moment of the start.
- **The same, and it looks for the command by macOS's unique id of the parent:** 398 of 9,278 left at a random moment. If the runner dies during the start, macOS writes down `launchd`.
- **The same, and it looks by several signs:** none left.
- **A shell that waits and then becomes the command:** it changes the environment, and some shells drop names that they don't know.
- **Bun that waits and then becomes the command:** not built. One more start of Bun, 2 to 4 ms on Linux and 7 to 15 ms on macOS.

## Decision
1. **The watchdog starts first.** Once its start returns, it has no parent and a session of its own.
2. **The runner writes the command's group to the pipe,** right after the start.
3. **If the pipe closes without a group, the watchdog looks for the command** (`src/platform/untold.ts`). All of this has to fit: it leads a group, it has lost its parent, it started after the watchdog, and it has the very environment that the runner gave it. That is compared as a hash, without what a shell changes by itself.
4. **Without a watchdog the command doesn't start.** Before, it was started and ended at once.

It uses `/bin/dash` where there is one: on macOS that takes half the time of `/bin/sh`.

## Consequences
- None left, in the same trials: of 14,231 on macOS and 21,275 on Linux once the command was there, and of 13,753 and 17,483 at a random moment of the start.
- A start takes about 2 ms longer on Linux, and 3 to 4 ms on macOS.
- A command that changes its own environment in that same moment isn't found, such as `env -i`. With a service its mark still leads to it, if it kept that.
- Somebody else's process would be ended only if all the signs fit it.
- The pipe is now made before the command, which must not get an end of it. Linux closes it by itself, and on macOS `Bun.spawn` does. The tests of a forced kill would show it if a newer Bun didn't.
- In the list of processes a watchdog shows the id of the runner, no longer the group of the command.
- Not tried: Alpine, macOS on x64 and Linux on arm64.
