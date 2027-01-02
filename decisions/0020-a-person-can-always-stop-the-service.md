# 0020. A person can always stop the service

- **Status:** Accepted
- **Date:** 2027-01-02
- **Amends:** 0008

## Context
As built in unreliable-mirrors/kirokiu#18. On a full computer `kirokiu service stop` failed with "no answer for 3 seconds", and nothing else in kirokiu could end the service.

What made it late then couldn't be shown. With seven busy threads for each processor, one question took 1.0 to 3.5 s. In five of six cases that was nearly all the asking command's own wait for a processor, which it took for silence of the service. Nothing was found in the service that blocks for seconds.

## Options considered
- **Only wait longer:** doesn't help with a service that hangs.
- **Any command ends a service that is slow:** a full computer would then lose its service again and again, just when it is needed.
- **Only `service stop` ends it by force,** after a longer wait.

## Decision
**`service stop` waits up to 30 s, and then ends the process by force.** It says so both times. The same goes for a service that was told to stop and is still there 10 s later. Nothing else ends one by force.

**It must be shown to be the service:** it started when `service.json` says, and its command is that of a service of this home. What can't be read counts as "no". On Windows a handle is held from before the look until the end, so that no other process can get the id in between.

**How long a question waits is counted in the asker's own running time,** in steps of 100 ms, and not by the clock.

`service status` says "busy or hangs" when there is no answer, and ends with 0. It ends with 1 only if no service runs.

## Consequences
- Runs go on after an end by force as after any other, and the next service takes them over.
- On a starved computer 3 s and 30 s can be longer by the clock.
- A service that somebody started by hand in another way may not be recognised. Then it is left alone, and the message says to delete `service.json`, after which it ends by itself unless it hangs.
- On macOS and Linux some microseconds remain between the look and the end.
- Too little memory as a cause wasn't tried out.
