# 0008. How the service stays the only one, and up to date

- **Status:** Accepted
- **Date:** 2027-01-01
- **Amends:** 0001, 0006

## Context
As built in unreliable-mirrors/kirokiu#4. ADR 0001 wants one service that is safe to restart. The first design left open how ten commands that start one at the same moment end up with one, how an update is noticed, and how a turn survives when the service ends between granting it and saying so.

## Options considered
For "only one":
- **The port:** another program may have it, and `config.json` may name another one meanwhile.
- **A file with a process id:** stays behind when its process is killed.
- **The lock of an empty SQLite database:** the system frees it however the process ends, and Bun has it already.

For "up to date":
- **The version alone:** is seldom raised between releases, so an update from GitHub would go unnoticed.
- **Any difference restarts the service:** two installations on one computer would restart each other's for ever.
- **A higher version, or changed files of its own.**

## Decision
- **One lock for each home folder,** `service.lock`, held for as long as the service runs.
- **A service makes room** when a command has a higher protocol or version, or when its own files aren't those that it started with. A lower version never restarts it.
- **A turn is written down before its runner hears of it.** Each run has a key that its runner made, and the same key always gets the same turn. Only runners that are connected are granted one.
- **What is left of a lost run** is found by `KIROKIU_RUN` *and* `KIROKIU_HOME`. By the first alone, as ADR 0006 has it, run 1 of a test would end the real run 1.
- **On Windows the step that starts the service always uses `CreateProcessW`,** also where ADR 0006 has `Bun.spawn`: one way instead of two, and no handle of the caller is passed on.
- **The service works in the home folder,** not in the folder it is installed in, which Windows couldn't replace while it runs.
- **Commands don't use `fetch`:** where `HTTP_PROXY` is set, Bun sends even requests to 127.0.0.1 there, with the token.

## Consequences
- An update takes effect with the next command, and no run is lost.
- `kirokiu service stop` while runs go on is in effect a restart, as their runners start a new one.
- Every new service grants nothing for 10 s, so the first command after the computer starts waits that long too.
- On Windows the privacy of `~/.kirokiu/` rests on that of the user's own folder. A new home somewhere else is closed by kirokiu, and one that existed before stays as it is.
