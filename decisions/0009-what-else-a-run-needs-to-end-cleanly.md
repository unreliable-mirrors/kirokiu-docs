# 0009. What else a run needs to end cleanly

- **Status:** Accepted
- **Date:** 2027-01-01
- **Amends:** 0006

## Context
As built in unreliable-mirrors/kirokiu#5. ADR 0006 found out how a process tree is ended, with small scripts. Building `kirokiu run` on it showed what those scripts couldn't: the installed command, a kill of the caller's whole group, and programs that open their output again.

## Options considered
For the command's output:
- **A terminal of its own:** colours and progress bars stay, but both outputs become one, and the log fills with control characters.
- **Pipes:** what the command prints goes on byte for byte, and its two outputs stay apart.

## Decision
- **On Windows the runner watches `kirokiu.exe`.** What Bun installs is a small program that starts Bun and waits, and it is the one that tools end. Without this the runner and its command went on. The runner looks every 200 ms, and ends when it is gone.
- **The watchdog on macOS and Linux has a session of its own.** Otherwise whoever ends the caller's whole group ends the watchdog too.
- **The turn is freed only once the tree is gone.** On Windows the runner first ends the others in its job, so that their memory is free for the next run.
- **Pipes of our own on macOS and Linux.** Those of `Bun.spawn` are sockets, which a command can't open again as `/dev/stdout`.
- **The command writes to a pipe, not to a terminal.**
- **A run inside another one,** or with `CI` set, has no number, log or report of its own. `KIROKIU_RUN` is believed as it is.

## Consequences
- Most programs leave out colours and progress bars. `FORCE_COLOR=1` often brings the colours back.
- On Windows with `2>&1`, lines of the two outputs may change places. On macOS and Linux their order is exact.
- A `.cmd` or `.bat` file can't be given an argument with a line break: the run fails and says so.
- On CI nobody ends what left the command's group on macOS and Linux.
- A launcher that takes the place of `kirokiu.exe` has to keep its name, or the runner has to learn the new one.
