# 0012. How others look at the queue and hold a turn

- **Status:** Accepted
- **Date:** 2027-01-01
- **Amends:** 0005, 0010

## Context
As built in unreliable-mirrors/kirokiu#6. The architecture named `queue`, `tail`, `wait` and `hold`, but not what they do without a service, how they end, or which program a `hold` belongs to. And tests of the bridge showed the race that ADR 0010 had left open.

## Options considered
For looking while no service runs:
- **Say that nothing runs:** it may be wrong, as runs go on without a service.
- **Read the database:** it doesn't tell which runs still live.
- **Start a service, and ask it.**

For the end of a `hold`:
- **Only when its input closes:** it stays for ever if somebody else keeps that open after the script was killed.
- **Also when the program that called it is gone.**

For the file of a dead run in the older queue:
- **Read it again and delete it:** somebody may replace it between the two, and then theirs is deleted.
- **Move it aside, look at it, and put it back if it is another one.**

## Decision
- **`queue`, `tail` and `wait` start a service if there is none,** and go on through a restart of it. If none answers they end with 69, and `queue` prints nothing.
- **`tail` ends with 0 whatever the result,** and `wait` with the run's exit code. Both end with 66 if there is no such run, and `wait` with 75 if the run has no code: it is lost, or it gave up waiting.
- **A `hold` ends when its input closes or its caller is gone.** On Windows, where others are in between, it looks past `kirokiu.exe`, a shell that only calls kirokiu, and the copy that Git's sh makes of itself. `--pid` names another program.
- **A `hold` on CI prints `granted 0`.** The script sets `KIROKIU_RUN=0` then, which counts as being inside a turn.
- **The bridge moves a dead run's file aside before it deletes it.**

## Consequences
- Looking at the queue after a restart of the computer takes as long as starting the service.
- `npm run`, `bun run` and `bunx` between a script and its `hold` count as the caller. The script has to use `--pid`.
- A `hold` whose caller was killed mostly counts as passed, as that looks the same as letting go.
- With two processes that raced for one file, the old way lost the other's file in 2 of 2,440 rounds, and the new one in none of 5,042. In 3 of those the file was away for a moment. If somebody takes the place just then, one run too many goes on until one ends.
