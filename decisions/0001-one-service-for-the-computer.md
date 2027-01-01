# 0001. One service for the computer, instead of files that each project handles

- **Status:** Accepted
- **Date:** 2027-01-01

## Context
Several projects share a queue of lock files. Each has its own copy of the script, and the copies have drifted: some don't know the newer rules, so a measurement that should be alone isn't. Each improvement means changing every project.

## Options considered
- **A shared library:** the same code, but each project has its own version of it, so they drift again.
- **One command without a service, with files or SQLite:** nothing to keep running, but each waiter has to decide for itself, and planning ahead and a live dashboard are hard.
- **One service that decides for all.** One more program that may fail, so it has to be simple to start and safe to restart.

## Decision
A local service decides, and every project calls the same installed command. It is written in TypeScript on Bun, which the existing scripts use, and which brings a server and SQLite. The command starts the service when it is needed.

If the service can't start, a run fails and says why. It never goes on unqueued: that would bring back, unseen, the problem that kirokiu is for.

## Consequences
- The rules change in one place.
- Every developer installs kirokiu.
- An error in it holds everybody up, so restarts must never lose a run.
