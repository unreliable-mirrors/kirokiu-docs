# 0006. How a process tree is measured and ended

- **Status:** Proposed (being written; the two parts below are firm)
- **Date:** 2027-01-01
- **Amends:** 0002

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
- Windows keeps an ended process as long as somebody has a handle on it, hence the exit code. `OpenProcess` fails for a process of another user, which is never ours.
- `bun:ffi`: declare handles as `i64`, as `-1` (this process) doesn't fit in a `ptr`.
