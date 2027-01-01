# 0010. The older queue's places are a rule of the scheduler

- **Status:** Accepted
- **Date:** 2027-01-01
- **Amends:** 0005

## Context
As built in unreliable-mirrors/kirokiu#8. With the bridge on, a run needs a lock file of the older queue and has to fit by kirokiu's own rules. The older scripts can't be changed, and each looks for itself every few seconds.

## Options considered
- **Look for a file after the scheduler has decided:** the scheduler stays as it was. But a run that gets no file has no honest reason and no expected start, and others could pass it without limit.
- **The places as one more rule of the scheduler:** reasons, the reservation and the expected start follow from the rules that are there already.

## Decision
- **The scheduler knows the places.** Those of the older queue count as running ordinary places for 10 minutes, and their memory only as what is missing from what is free. If somebody takes a file first, the scheduler is asked again with one place less.
- **A file belongs to the run whose runner's id is in it,** and nothing else is kept. So a new service knows its files again.
- **After a dead one's file is deleted, the place stays empty for 1 s.** An older script that saw the same file may be about to delete it, and would delete ours.
- **If the files can't be used, runs wait for 30 s and then go on without them,** never more than there are places. `service.log` and `queue` say so. A queue that stands still for ever would be worse than two that don't know of each other for a while.
- **The folder is that of the service,** so of the command that started it.

## Consequences
- With the bridge off nothing changes.
- **A moment stays in which both sides may take one place:** between reading a file again and deleting it, as the older scripts do it too. Then one run too many goes on until one ends. How likely that is wasn't measured.
- Two older scripts that see the same dead file can both take it, as they could before.
- A `kirokiu run` inside a turn of the older queue takes a second place. If that has the only one, or if the run is `--alone`, it waits for ever. A project that moves has to move the whole script.
- Agents with another temporary folder are in another older queue, which the bridge doesn't see. `queue` says where it looks.
