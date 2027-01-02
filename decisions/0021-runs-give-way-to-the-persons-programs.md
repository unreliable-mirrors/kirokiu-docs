# 0021. Runs give way to the person's programs

- **Status:** Accepted
- **Date:** 2027-01-02
- **Amends:** 0002, 0006

## Context
As built in unreliable-mirrors/kirokiu#19. When runs use all processors, the editor, the browser and kirokiu's service get slow too. The scheduler prevents most of that, but a run may need more than expected, and one may always start.

## Options considered
- **Windows, a priority set by the job:** holds for the runner too, and no program in it can choose a lower one.
- **Windows, one that the command inherits** from the runner, which has it only while it starts the command.
- **macOS, `nice`:** changes nothing there, not even 19.
- **macOS, `taskpolicy`:** "utility" comes below ordinary programs, and "background" gets hardly anything beside others.
- **Linux, `nice` alone:** counts only within a session where Linux divides the processors by session.

## Decision
**What `kirokiu run` starts is a little below normal from its first moment,** and the service, the runner and the watchdog stay at normal. There is no option for it. What is lower already stays so, and if it can't be set, the run goes on without.

- **Windows:** "below normal", inherited. The runner's thread is raised meanwhile, or on a full computer it waited up to 5 s to get on.
- **macOS:** `taskpolicy -c utility`, and a `nice` of 10 that only shows.
- **Linux:** a `nice` of 10, and the same for the command's session.

Share of one processor that an ordinary program got beside a run that used all, and how long its 2 ms of work took:

| | Before | After |
|---|---|---|
| Windows, 8 processors | 79%, 15.9 ms | 100%, 5.6 ms |
| Windows on CI | 78%, 14.8 ms | 100%, 2.9 ms |
| Linux on CI | 69%, 1.7 ms | 98%, 1.3 ms |
| macOS on CI | 71%, 7.7 ms | 100%, 7.1 ms |

With processors to spare no run took measurably longer.

## Consequences
- A run takes longer while the person's programs want the processors. What is learned of its time includes that.
- A service that was started from inside a run goes back to normal on Windows. macOS and Linux don't let a user do that, so it stays lower, and its log and `doctor` say so.
- A `hold` changes nothing, as its caller isn't kirokiu's.
- On Linux it doesn't reach past a cgroup with a share of its own, as in containers and on some desktops.
- On macOS and Linux it is `nice` that says so if the system can't start the command after all.
- Not tried: whether "utility" takes longer on a Mac of one's own, whose slower cores may get it, and Alpine and NixOS.
