# 0006. How a process tree is measured and ended

- **Status:** Accepted
- **Date:** 2027-01-01
- **Amends:** 0002

## Context
ADR 0002 says that stopping the runner in any way ends the whole tree, and ADR 0003 needs to know what the tree uses. Both differ between systems, so small scripts tried them out before anything is built on them (unreliable-mirrors/kirokiu#1).

**Where it ran,** always with Bun 1.5.0:
- **Locally:** Windows 11 x64, 8 logical processors, busy with other work, in a real agent's shell, which is in somebody else's job.
- **On CI** (GitHub Actions): Windows x64 and arm64, macOS arm64 and x64, Linux x64 and arm64. Nobody has tried macOS or Linux by hand.

## Options considered
- **`bun:ffi`:** calls the system directly, and adds nothing to install. It did all that is needed on the six.
- **A small native helper:** could start a command inside a job without being in it itself. But it means a binary for each of six kinds of computer, built and published somewhere, as `bun install -g github:...` can't build it. Not built, as `bun:ffi` is good enough.
- **On Windows, the runner stays outside the job** and puts the command in after starting it: a grandchild escaped 19 of 30 times on the busy computer (0 of 60 on CI x64). Too late is too late.
- **On Linux, the runner adopts orphans** (`PR_SET_CHILD_SUBREAPER`): finds all that left the group. But Bun doesn't bury them (10 of 10 stayed zombies until `waitpid` was called), and a service started by the runner would become its child again. The mark below finds the same ones.
- **On Linux, a cgroup** through `systemd-run --user --scope`: the command worked on CI. It needs systemd and a user session, which a container often lacks. Not pursued.

## Decision
`bun:ffi`, without a helper. Windows: a job. macOS and Linux: a session of its own, a watchdog, and a mark in the environment.

## Ending on Windows
1. The runner calls `CreateJobObjectW(null, null)`, then `SetInformationJobObject` with class 9 and 144 bytes, of which only the flags at offset 16 are set: `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` (`0x2000`).
2. `AssignProcessToJobObject(job, GetCurrentProcess())`, and only then `Bun.spawn`. Keep the handle open and never close it. If a call fails, don't start the command.
3. To end everything, the runner just ends. Windows closes the handle and ends the rest.

Everything was gone each time, grandchildren, detached ones and `start /b` included. Milliseconds until the last one was gone, median and worst:

| The runner | Local, 10 times | CI x64, 50 times | CI arm64, 50 times |
|---|---|---|---|
| is killed by force | 27, 36 | 6, 10 | 6, 8 |
| is ended by `taskkill /F` (its own time counted) | 447, 1031 | 55, 81 | 71, 84 |
| gets Ctrl+C | 156, 282 | 14, 130 | 29, 528 |
| gets Ctrl+Break | 155, 249 | 17, 139 | 27, 31 |
| ends because the command did, leaving children | under 1 | under 1 | under 1 |

(Medians on CI are of the first 30. The last row was measured 10 and 20 times.)

- It works inside somebody else's job, and a runner inside a runner works too. What the runner started before it was in the job doesn't get in the way.
- 860 starts in a row (60 local, 800 on CI) gave the right exit code and output. 100,000 queries in a row never failed, three times on CI and once locally.
- **Ctrl+C reaches the command too,** and it may end before the runner's own handler runs. Its code is then `0xC000013A`, which Bun shows as 58.
- **Exit codes:** Bun keeps only the lowest 8 bits. 300 reads as 44, and 256 as 1. `process.exit(256)` ends with 0. To pass a code on exactly: `OpenProcess(0x1000, 0, id)` right after the start, `GetExitCodeProcess` at the end, then `ExitProcess`. At the very least, something that isn't 0 must never become 0.
- **What can leave the job:** only what another program starts for the command, such as WMI or the task scheduler. Kirokiu doesn't see it.

## Ending on macOS and Linux
1. `Bun.spawn` with `detached: true` makes a new session, and so a group whose id is the command's process id. The command has no terminal of its own then, and Ctrl+C reaches only the runner.
2. On SIGINT, SIGTERM and SIGHUP the runner sends SIGTERM to the group (`process.kill(-id)`), waits until it is empty, at most 2 s, and then sends SIGKILL. It does the same when the command has ended by itself, for what is left. If a signal ended the command, `exited` gives 128 and its number.
3. **A watchdog ends the group if the runner is killed by force.** Nothing else does: without it everything went on, 0 of 200 times gone. It is `sh`, holding the end of a pipe that closes when the runner dies:

   `sh -c 'exec 3<&0; (read x <&3 && exit; kill -9 "-$0") &' <group id>`

   At a normal end the runner writes a line to the pipe, and the watchdog ends too. None was left over.

| All gone, 20 times each on the four | Result | Milliseconds, median and worst |
|---|---|---|
| SIGINT, SIGTERM or SIGHUP, with a child that ignores them | all | 2010 to 2205, 2296 |
| killed by force | all | 5 to 7, 23 |
| every descendant of the runner killed by parent id | all | 7 to 13, 48 |
| command ended by itself, after the runner has ended | all | under 1, 2 |

- With other tests beside them, the signals took 2.6 s at worst.
- **Each detail of the watchdog counts.** The `&` leaves it without a parent: otherwise it dies with the others when an agent's tool kills by parent id, and orphans of the command live on (1 of 80 gone). Linux's `sh` doesn't take `kill -9 -- -id` (0 of 100 gone). The pipe must be our own: `pipe2(fds, O_CLOEXEC)` on Linux and `pipe` on macOS, made after the command was started, with the reading end given as `stdin` and closed after. Bun's own pipe seems to close once the first `sh` has ended, and then the watchdog ends the command at once.
- **What leaves the group** (its own session, such as a daemon) isn't ended by it. It was found like this, 10 times on each of the four:

| | By parent id | By the mark |
|---|---|---|
| parent still lives | 10 of 10 | 10 of 10 |
| parent is gone | 0 of 20 | 20 of 20 |

- **The mark is `KIROKIU_RUN=<id>` in the environment,** which children inherit. Linux: `/proc/<id>/environ`. macOS: `sysctl` with `{1, 49, id}` (`KERN_PROCARGS2`), which also worked for the system's own `sleep`. Compare up to the closing zero byte, or run 1 finds run 12. After a SIGKILL to all that had the mark, nothing was left, 60 of 60 times.
- So at the very end the runner also ends what has its mark. **Not a runner inside another turn:** it has the same mark as everything around it, and ends only its own group. And never for a `hold`, whose caller isn't ours to stop.
- A program that clears the environment and leaves the group and loses its parent isn't found.

**What the service cleans up** when a runner is gone without a word: on macOS and Linux, every process of this user with the mark of that run, unless it is a `hold`. Nothing on Windows. So each run needs an id that is never used again. **The service itself must not have the mark:** the step that starts it removes `KIROKIU_RUN`.

## Starting a service that outlives its caller
Stopping a shell ends more than the shell. Agents' tools end every descendant that they find by parent id, and on Windows also whatever is in the same job. So `detached: true` in `Bun.spawn` isn't enough on any system.

**In two steps, on all three systems.** The runner starts a *step* (kirokiu itself, with a hidden command), detached and with no input or output. The step starts the service in the same way and ends at once. Then no parent id leads from the caller to the service. The step costs about 20 ms on CI.

| Started by | Caller's tree ended by parent id | Caller's group ended by HUP and KILL (macOS, Linux) |
|---|---|---|
| a plain child | 0 of 13 | 0 of 13 |
| `detached` | 0 of 13 | 13 of 13 outlive it |
| two steps | 13 of 13 outlive it | 13 of 13 outlive it |

These are for each of macOS arm64, macOS x64, Linux x64 and Linux arm64 on CI, the caller being alive when it is ended. Windows gives the same with `taskkill /T /F`: `detached` 0 of 13 on CI and 0 of 3 locally, two steps 13 of 13 and 3 of 3. In a real agent's shell on Windows, stopping a background task ended a service that was only `detached`, and not one started in two steps.

**On Windows the step also has to leave the job.** It looks at the innermost job that it is in (`IsProcessInJob`, then `QueryInformationJobObject` with a null job, class 9, flags at offset 16):

1. In no job: `Bun.spawn`, detached.
2. The job allows breakaway (`0x800` or `0x1000`): `CreateProcessW` through `bun:ffi` with `CREATE_BREAKAWAY_FROM_JOB | CREATE_NEW_PROCESS_GROUP | DETACHED_PROCESS` (`0x01000208`), inheriting no handles.
3. The job ends its processes when it closes (`0x2000`) and allows no breakaway: through WMI, whose processes belong to nobody's job. PowerShell 5.1 with `([wmiclass]'Win32_Process').Create(<command line>, $null, <startup>)`, where the startup is `([wmiclass]'Win32_ProcessStartup').CreateInstance()` with `ShowWindow = 0`.
4. Otherwise: as in 1.

- This outlived a job that ends with its caller 5 of 5 times locally and 13 of 13 on CI (x64), both with breakaway and without. Plain `detached` and two steps alone: never.
- `CreateProcessW` with the breakaway flag says that it worked even if the process is still in an outer job. So its result proves nothing, and the flags have to be read first.
- WMI takes about 0.4 s on CI, 2 to 4 s the first time, and about 4 s on the busy local computer. Don't use `New-CimInstance` for the startup: on Windows arm64 that took 22 s.
- The step removes `KIROKIU_RUN` from what it passes on, or the service would be taken for a part of that run.
- WMI doesn't pass the caller's environment on. Give `KIROKIU_HOME` and whatever else counts on the command line.
- Only the innermost job can be read. One further out that ends with the caller and allows no breakaway wouldn't be noticed.

**A runner that is in its own job already** (the service ended in the middle of a run) adds `JOB_OBJECT_LIMIT_BREAKAWAY_OK` to that job, starts the step, waits for it to end, and takes the flag away again. Case 2 applies then. The new service outlived the runner 10 of 10 times locally.

## Reading when a process started
Compare as text, and only for equality. A process that has ended but isn't gone counts as gone.

| System | Call | Value |
|---|---|---|
| Windows | `OpenProcess(0x1000, 0, id)`, `GetProcessTimes`: the first of four 8-byte values. Then `GetExitCodeProcess`: anything but 259 means that it has ended. Close the handle. | 100 ns since 1601 |
| macOS | `proc_pidinfo(id, 3, 0, buffer, 136)` in `libSystem.B.dylib`, which returns 136. Seconds (u64) at offset 120, microseconds at 128. The state (u32) at 4 is 5 for a zombie. | microseconds since 1970 |
| Linux | `/proc/<id>/stat`, after the last `)`: the 20th word. The first is `Z` or `X` if it has ended. | ticks (usually 10 ms) since the computer started |

- Two programs read the same value for the same process on all systems.
- On Linux, keep `/proc/sys/kernel/random/boot_id` with it: the ticks begin again at each start of the computer.
- Windows keeps an ended process as long as somebody has a handle on it, hence the exit code.
- `bun:ffi`: declare handles as `i64`, as `-1` (this process) doesn't fit in a `ptr`.

## Measuring
**Memory: what the tree has for itself alone.** A test program took 400 MB in several ways on CI, and the free memory of the computer was read before and after:

| MB | Windows: working set | private working set | **committed** | macOS: resident | **footprint** | Linux: RSS | **PSS, anonymous** |
|---|---|---|---|---|---|---|---|
| asked for, not used | 17 | 3 | 446 | 15 | 5 | 29 | 3 |
| used | 417 | 403 | 446 | 415 | 405 | 429 | 403 |
| a file read through a map | - | - | - | 420 | 5 | 430 | 3 |
| used, then forked 4 times | - | - | - | 412 and 822 | 407 and 811 | 2032 | 404 |

- **Windows: committed,** for the whole job at once. `QueryInformationJobObject` with class 28 gives two u64: now and peak. The private working set says exactly what physical memory is lost (403 of 404). But Windows refuses memory when the *commit* limit is reached, and the computer used here had 3.0 GB of physical memory free and 6.3 GB of commit. Committed is never too low, costs one call, and its **peak catches what samples miss:** 400 MB held for 0.3 s showed as 447 in the peak and as 41 in the sample. A Bun program that does nothing commits about 45 MB.
- **macOS: `phys_footprint`,** from `proc_pid_rusage(id, 4, buffer)`, 296 bytes: footprint at 72, the process's own peak at 240. (The two numbers in the fork row are x64 and arm64. The Python there differs, and it is not known why.)
- **Linux: `Pss_Anon + Pss_Shmem + SwapPss`** from `/proc/<id>/smaps_rollup`. RSS counts shared memory once for each process, five times too much after forks. All of PSS counts files that the system can take back.
- On macOS and Linux a peak of 0.3 s between two samples isn't seen. On macOS, 240 helps as long as the process lives.
- The free memory read on Linux, and on macOS arm64, jumped by hundreds of MB between tries. Only the numbers of the processes were steady, so the choice there rests on them and on Windows and macOS x64, where both agreed within 3%, except that a mapped file counts as lost on macOS.

**Processor time: the system's own sum, not samples of each process.** Children that start and end between two samples are lost otherwise. Seen with a sample every 2 s:

| | Each process as last seen | As below |
|---|---|---|
| 10 children of 0.3 s, one after another | 1 to 8% | 61 to 67% while it runs, all at the end |
| 2 children of 2 or 3 s | 50 to 83% | 99 to 100% |

- **Windows:** the job, class 1, 48 bytes: user time at 0 and kernel time at 8, in 100 ns, children that have ended included. Always complete.
- **macOS and Linux:** add up each process's own time and that of the children it has waited for. Never let the sum go down. At the end take `resourceUsage()` of the command, which is complete for all that was waited for. Linux: words 12 to 15 after the `)` in `/proc/<id>/stat`, in ticks. macOS: u64 at 16, 24, 96 and 104 of `proc_pid_rusage`, times `mach_timebase_info` (it isn't nanoseconds on arm64).
- The tree is the group, what hangs from the runner by parent id, and what was seen before, by id and start time. Without the runner itself, or the watchdog. On Linux also what has the mark.
- On Windows the runner is in its own job: take off its own time and memory.

**What measuring costs,** in processor time for each sample:

| | ms | Every 2 s |
|---|---|---|
| Windows: job, processor and memory | 0.003 CI, 0.016 local | 0.001% of a processor |
| Windows: table of all processes (342 local) | 0.6 CI, 4.4 local | 0.03%, 0.22% |
| macOS: a group of 20, by `proc_listpids(2, group)` | 0.05 arm64, 0.23 x64 | 0.003%, 0.01% |
| macOS: all processes (345 and 299) | 1.1 arm64, 7.6 x64 | 0.06%, 0.38% |
| macOS: looking for the mark in all | 29 arm64, 95 x64 | 1.5%, 4.8%: **only at the end** |
| Linux: all processes (about 200), and memory of 20 | 1.6 to 1.9 | 0.09% |
| Linux: looking for the mark in all | 0.5 to 0.7 | 0.04% |
| Linux: memory of one process of 1000 MB | 3.2 to 3.9 | 0.2% |

The last one grows with the memory in use. At many GB it would pass 1% (reckoned, not measured): measure memory less often then.

**For `hold` on Windows,** the caller isn't in our job, but `hold` can put it in one while it runs: `OpenProcess(0x101, 0, caller)`, then assign it to a job with the flag `0x800` and **without** `0x2000`, so that nothing ends with it. Tried on CI and locally, also twice in a row, and with a runner inside.
- What the caller starts from then on is counted. What it had started before isn't.
- The job begins with the processor time that the caller has used already: take that off. Its memory is right from the start.
- The caller stays in that job until it ends. The alternative is the table of all processes (`NtQuerySystemInformation`, class 5) followed by parent id, where a child's parent must have started before it. It misses short children, as above.
- On macOS and Linux: the caller's descendants by parent id, without `hold`, with the time of children waited for.

## Consequences
- The runner needs no service to end its tree, so this holds with `CI` set too. The service is the second line, and the only one for what left the group.
- On macOS and Linux each run has one more small process, the watchdog.
- There is a moment of milliseconds between the start of the command and that of the watchdog. A runner killed just then leaves its command to the service.
- A command that wants the terminal itself (`/dev/tty`) hasn't got one on macOS and Linux.
- Only Bun 1.5.0 was tried. The tests of `run` have to cover all this on the three systems, so that a newer Bun can't break it unseen.

**Not tried:** macOS and Linux in a real agent's shell or a real terminal, containers, memory that is swapped out or compressed, shared memory on Windows, a computer where policy forbids WMI, logging out, and sleep. Free memory as such was read only to compare: on macOS, which number includes all that the system can take back is still open, for the issue that measures the computer.
