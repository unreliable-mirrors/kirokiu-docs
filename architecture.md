# Architecture

The design before the first line of code. Where the code departs from it, this page changes too (see the SOP).

## The parts
```
agent ── kirokiu run ──┬── the command and all it starts
                       │     (output to the agent and to a log file)
                       └── service on 127.0.0.1 ── SQLite
person ── dashboard ───────┘
```

- **The service** decides who goes, keeps the history, serves the dashboard and keeps the computer awake while something runs. One for each user on a computer. It starts no commands.
- **The runner,** `kirokiu run`, asks for a turn, starts the command as its own child, measures it and reports. There is one for each run.
- **The dashboard** is a web page that the service serves.

All in TypeScript on Bun, in one package. Everything is in `~/.kirokiu/`, or in `KIROKIU_HOME`: `kirokiu.db`, `logs/<id>.log`, `config.json`, `service.json` (process id, port, version, token), `service.lock`, `service.log` (at most 2 MB with the older part), `service-error.json` (why the last start failed), and from setup `kirokiu-rules.md`, `kirokiu-hook.ts`, `setup.json` (what it did) and `backups/`.

Bun would use the `.env`, `bunfig.toml` and `tsconfig.json` of the folder that a program is started in, and they can run code. So everything of kirokiu that Bun starts gets flags that have it read empty ones: the command in the first line of `src/cli.ts`, and the service and the hook by `aloneFlags` ([ADR 0014](decisions/0014-nothing-of-a-projects-folder-runs-inside-kirokiu.md)). The command that kirokiu runs still uses its own.

## Commands
- `kirokiu run [--long | --alone] [--work N] [--by WHO] <name> -- <command...>`: waits for a turn, runs, and ends with the command's exit code. `--work` is how much there is to do, such as the number of matches: the expected time grows with it.
- `kirokiu hold [--long | --alone] <name>`: for scripts that do their work themselves. Prints `granted <id>` when it has the turn, and keeps it until its input closes or the program that called it ends. If that program ends first, it waits up to 2 s for its input to close, and then counts as let go; otherwise it was stopped ([ADR 0018](decisions/0018-what-ends-with-what-as-built.md)). It measures the process tree of that program (`--pid` for another), as the work is done there, and never stops it. On Windows it puts that program in a job for this, one that ends nothing, and what the program had started before isn't counted. There it looks past `kirokiu.exe`, a shell that only calls kirokiu, and the copy that Git's sh makes of itself. Inside another turn it prints that turn's id, and on CI `0`. That program sets `KIROKIU_RUN=<id>` for what it starts.
- `kirokiu queue [--json]`, `kirokiu tail <id>`, `kirokiu wait <id>`, `kirokiu stats [name]`. The first three start the service if there is none, as only it can tell which runs still live, and go on through a restart of it. `tail` reads the log file itself and ends with 0 whatever the result. `wait` ends with the run's code, or with 75 if it has none (lost, or gave up waiting). Both end with 66 if there is no such run ([ADR 0012](decisions/0012-how-others-look-at-the-queue-and-hold-a-turn.md)).
- `kirokiu open` opens the dashboard, `kirokiu sop` prints the rules, `kirokiu setup` prepares a computer, and `kirokiu doctor` says what is wrong.
- `kirokiu service stop | status`. `stop` waits up to 30 s for a busy service, and then ends its process by force. `status` ends with 1 only if none runs.

There is no command to stop or move somebody else's run: that is for a person, on the dashboard. This is a rule against mistakes, not a wall: whoever can read `service.json` could get round it.

## The life of a run
The runner first looks for the program, and ends with 127 if there is none, or 126 if it can't be started. So a typing mistake doesn't wait for a turn.

1. The runner finds the service, or starts it and waits up to 10 s. It does so through a short step that starts the service detached and ends, so that no parent id leads from the runner to the service: agents' tools end what they find that way. On Windows the step also leaves the job it is in. If that fails it says why and ends with exit code 69. **It never runs the command unqueued.**
2. It sends the name, flags, command, folder, project, branch, commit, who asks, and its process id with that process's start time. It keeps a WebSocket open.
3. While it waits it prints its place, what it waits for and the expected start, and again only when its place changes. While a new service begins it says so once, and then the first real reason.
4. Once granted it starts the command with `KIROKIU_RUN=<id>`. Any `kirokiu run` or `hold` inside sees that and starts at once, as part of the same turn: without a service, a number or a log of its own. Its output is in the log of the outer one. The command writes to a pipe, not to a terminal.
5. Every 2 s, and sooner at first, it reports the processor time and memory of the whole process tree, without itself, and once more when the tree has ended. Where looking takes long, as on Linux with many GB in use, it looks less often, so that it stays under 1% of one processor.
6. When the command ends, the runner ends what is left of its tree, and only then reports the exit code, which frees the turn. It passes the code on exactly.

**Stopping the runner, in any way, stops the whole tree** ([ADR 0006](decisions/0006-how-a-process-tree-is-measured-and-ended.md), [ADR 0009](decisions/0009-what-else-a-run-needs-to-end-cleanly.md)).

- **Windows:** the runner puts itself in a Job Object that ends its processes when it closes, before it starts the command. Only what another program starts for the command, such as WMI, gets out. If the runner has to start a new service while it is in its job, it allows breakaway for just that moment. The installed `kirokiu.exe` only starts Bun and waits, so the runner ends when it is gone.
- **macOS and Linux:** the command gets a session and process group of its own. The runner sends SIGTERM to the group, and SIGKILL after 2 s. If the runner is killed by force, a watchdog does it: a small `sh` with a pipe that closes when the runner dies. It is there before the command, and has no parent and a session of its own, so it also outlives a kill of the caller's whole group. The runner tells it the command's group. If the runner dies before that, the watchdog looks for the command by its environment and its place among the processes. Without a watchdog the command doesn't start ([ADR 0017](decisions/0017-the-watchdog-is-there-before-the-command.md)).
- **Priority:** the command and all that it starts run a little below ordinary programs from the first moment, and the service, the runner and the watchdog don't: "below normal" on Windows, "utility" on macOS, and a `nice` of 10 on Linux, for the session too. A `hold` changes none ([ADR 0021](decisions/0021-runs-give-way-to-the-persons-programs.md)).
- **What left the group** is found by `KIROKIU_RUN=<id>` in its environment, together with the same `KIROKIU_HOME`, as another home may have a run with that number. The runner ends those last, and the service does it if the runner is gone. A runner inside another turn leaves that to the outer one, and nobody does it for a `hold`. Ids are never used again, and the service itself is started without the mark.

Kirokiu calls the system through `bun:ffi`, so it needs no program of its own in another language.

**With `CI` set,** `run` starts the command at once and `hold` grants at once, without a service. `CI=false` and `CI=0` count as not set. `KIROKIU_RUN` isn't set then, except by a script that uses `hold`, which sets it to 0.

**While something runs, the computer doesn't go to sleep by itself.** The service asks the system for it at its look every 2 s, and takes it back when nothing runs any more. The request ends with the service, however that ends. With less than 20% of battery and not plugged in it isn't asked for. Closing the lid or choosing to sleep works as ever. On Linux only logind heeds it, not GNOME or KDE. `keepAwake` in `config.json` turns it off ([ADR 0016](decisions/0016-the-service-keeps-the-computer-awake.md)).

**If the service ends,** commands go on. Each runner starts or finds a new one and says what it has. A new service grants nothing for its first 10 s, and counts every run in the database whose process (same id and start time) still lives. So an update never loses a run. Each run has a key that its runner made. A turn is written down before the runner hears of it, and a runner that connects again with its key gets the same turn. Only runners that are connected are granted one. A runner that had a place looks for a service for 60 s before it gives up. A service also ends if its `service.json` is gone, as no command could find it and it would keep the port.

**If a runner ends without a word,** its connection closes. The service checks the process id and start time, ends what is left of the run (not needed on Windows), and frees the turn. The start time matters: systems give old ids to new programs.

## What a run costs
Runs are of the same sort if the project (the name of the git remote, or else the folder) and the name are the same.

- **Memory:** the highest peak of the last 10 runs, plus 10%. Failed, stopped and lost runs count too, as they show at least what it needed.
- **What counts as its memory** is what the tree has for itself alone: committed memory on Windows, `phys_footprint` on macOS, and on Linux the anonymous and shared part of PSS, with what is swapped out. On Windows the peak is exact. On the others one that lasts less than 2 s may be missed, and a run under 0.1 s has no known memory.
- **Processor:** the 75th percentile of the average number of logical processors in use, over the last 10. Runs that were stopped or lost don't count.
- **A run that didn't pass never lowers what is expected:** memory and processors are also taken from the last 10 that passed, and the higher one counts ([ADR 0011](decisions/0011-a-failed-run-never-lowers-what-is-expected.md)).
- **A `hold` never lowers it either,** as one that did nothing, or whose caller was killed, looks like one that did its work. It isn't one of the runs that passed. It counts for memory and processors as a failed run does, and for time with the 75th percentile of the last 10 if that is more, but not for a run with `--work`. One that took less than 10 s, and less than 10 s of one processor, doesn't count at all ([ADR 0015](decisions/0015-a-hold-only-raises-what-is-expected.md)).
- **Time:** the median of the last 10 that passed, without `hold`s, per unit of work if `--work` is given. A run with `--work` is compared with others that had it, and one without with others without. If there are none, the others count as they are.
- **A run during which the computer slept** counts for memory only. The service notices it by not having looked for over 60 s.
- **Until there are 3 runs that passed,** `hold`s not among them, it counts as an *ordinary place*, 4 logical processors and 6 GiB, or as what was measured if that is more, and as 10 minutes if no time is known.
- **A run that waits is expected anew** when one of its sort ends. One that runs keeps what it was granted, and counts for more only while it uses far more.

## Who may start
A run starts when both fit:

- **Processor:** what all that run count for, and the expected use of its own, is at most the number of logical processors. A running one counts for what was expected of it. If it uses more than 1.5 times that, averaged over about 20 s, it counts for all it uses, until it is below 1.25 times ([ADR 0019](decisions/0019-a-run-that-uses-far-more-processors-counts-for-what-it-uses.md)). While its use isn't known, as after a restart of the service, it counts as expected.
- **Memory:** its expected peak is at most `free now − what running ones may still grow − 2 GiB`. A run may still grow by its expected peak less what it uses now. On Windows `free now` is the lower of free physical memory and what can still be committed, as runs are measured by what they commit. On macOS it is all but what programs have for themselves, what the system holds and what is compressed. On Linux a memory limit counts if it leaves less.

Besides that:

- **If nothing runs, the first one always starts,** however much it asks for. Otherwise a small computer would wait for ever.
- **Long runs leave room:** one starts beside another long run only if an ordinary place would still fit beside all long ones.
- **Alone** means that nothing else runs.
- **With less than 1 GiB really free,** nothing new starts, even if nothing runs, and the dashboard says so. Kirokiu never stops a run for its memory.

## Who goes first
1. A run that a person moved to the front, the last one moved first.
2. Runs that are `--alone`, in the order they came.
3. The rest by `(waited + expected time) / expected time`, highest first. Short ones go first, and everyone rises while waiting.

**The one in front that doesn't fit gets a reserved start:** the moment when enough running ones are expected to have ended. It keeps the reservation until it starts; only the first two sorts above come before it, and it is next after them. Others may start meanwhile only if they fit now and are expected to end before that moment. The moment is worked out again each time, as if those that passed weren't there, so they never move it later. A run that takes longer than expected is expected to need another quarter of the time it took so far. So nobody waits for ever, and no room stands empty beside a long run while short ones could use it, even if it takes much longer than expected.

The scheduler is a pure function: `(now, computer, running, waiting) → (start these, reservation, a reason for each that waits)`. The reasons are what `queue` and the dashboard show. It runs whenever something changes, and every 2 s.

## The old lock files
Projects that used the older file queue share `<temporary folder>/heavy-test-slots/`. While `bridge` is on in `config.json`, kirokiu takes part in it, so both can be used on one computer:

- There are `min(logical processors / 4, memory in GiB / 6)` places, rounded down, at least 1.
- A place is `slot-N.lock`, created exclusively, with a process id at the beginning of line 1 and a label on line 2, or behind the id. Kirokiu writes the runner's id. It is deleted at the end.
- A file whose process is gone is free. Read it again before deleting: if it changed, somebody has just taken it. One without an id is being written, and counts as taken for 10 s.
- A run takes one place, and `--long` only `slot-1.lock`.
- `--alone` writes `wants-all.lock` in the same way, then takes all places in order, and deletes `wants-all.lock` once it has them.
- While somebody else has `wants-all.lock`, nobody takes `slot-1.lock`. The others may be taken only while `slot-1.lock` belongs to a living process that isn't the one in `wants-all.lock`.

With the bridge on, a run needs both a file and the rules above, so never more run than there are places. The places are one more rule of the scheduler: those of the older queue count as running ordinary places for 10 minutes, and their memory only as what is missing from what is free ([ADR 0010](decisions/0010-the-older-queues-places-are-a-rule-of-the-scheduler.md)). Turn it off once every project on the computer has moved: only then can more small runs fit together.

- **A file belongs to the run whose runner's id is in it.** Nothing else is kept, so a new service knows its files again. If no service is there when a run ends, its file is that of a dead process, and free.
- **After a dead one's file is deleted, kirokiu leaves the place empty for 1 s.** Another script that saw the same file may be about to delete it. And it moves that file aside before it deletes it, and puts it back if somebody has just replaced it.
- **Ordinary runs take the last free place,** so that the first stays free for long ones.
- **The first that waits, if it is `--alone`,** has `wants-all.lock`. It gives its files back if it gives up, if another is moved to the front, or if too little memory is free and nothing else runs.
- **The folder is that of the service,** so of the command that started it. `service.log` and `queue` name it.
- **If the files can't be used,** runs wait for 30 s with that reason, and then go on without them, never more than there are places. `service.log` and `queue` say so.
- **`bridge` is read when the service starts.** Turned on, running ones get files as far as there are any. Turned off, files stay until their runners end.

## The database
- `runs`: id, the runner's key, whether it is a `hold`, project, name, command, folder, branch, commit, requester, flags, work, process id and start time, state (`waiting`, `running`, `passed`, `failed`, `stopped`, `lost`), times of asking, starting and ending, when it was moved to the front, when it got the reservation, whether it passed one that had it, exit code, processor seconds, peak memory, what was expected, and whether the computer slept meanwhile.
- `samples`: run, time, processors in use, memory. Kept 30 days.
- `computer`: time, processor and memory in use in all, free memory, number running and waiting. Written every 10 s, and kept 30 days.

Runs are kept for ever. Logs are kept 14 days, and each is cut at 50 MB with a line that says so. The schema has a version and moves forward by itself.

## The service and its safety
- HTTP and WebSocket on 127.0.0.1 only, port 4664, or the one in `config.json`.
- Every request of a command needs the token in `service.json`, which only the user can read. No browser ever gets it. `kirokiu open` gets a ticket that lets in one browser, once, within 2 minutes. That has a cookie then (`HttpOnly`, `SameSite=Strict`) and a key, both made from the token, and both end with the service. They open only the dashboard, and only its connection takes a person's orders ([ADR 0023](decisions/0023-how-a-person-gets-in-and-gives-orders.md)).
- It refuses requests with another `Host` or `Origin`, so that no website can reach it through the browser.
- Output of runs is shown as text, never as HTML.
- Logs may hold secrets that a command prints: they stay on the computer, readable only by the user.
- A service makes room for a newer one when a command has a higher protocol or version, or when its own files have changed since it started ([ADR 0008](decisions/0008-how-the-service-stays-the-only-one-and-up-to-date.md)). A lower version never restarts it. Runs go on, as above.
- Only `kirokiu service stop` ever ends a service by force, and only if the process started when `service.json` says and its command is that of a service of this home. Other commands that get no answer wait or give up. How long they wait is counted in their own running time, so that a command that got no processor doesn't take that for silence ([ADR 0020](decisions/0020-a-person-can-always-stop-the-service.md)).
- One lock for each home folder makes sure that only one runs. Its working folder is the home folder, and the token is new at each start.

## The dashboard
- **Now:** processor and memory with what is reserved, what runs (time so far and expected, use, who asked, folder), what waits (place, reason, expected start), and the live output of any run.
- **History** (`/history`) shows runs by day, week or month, the sorts, one sort with its last 50 runs, and expected against real. Its filters are in the address. It asks over the same connection as the first page, and its numbers come from the code of `kirokiu stats`. The service reads the past in pieces of 500 runs and lets everything else go on after about 4 ms of work ([ADR 0024](decisions/0024-the-history-is-read-in-small-pieces.md)).
- **A person can** stop a run, move one to the front, and pause the queue. Stopping asks the run's own runner, without force, and of a `hold` takes back only the turn. A pause is the file `paused` in kirokiu's folder and holds over a restart; what runs goes on.
- **Flags:** no output and no processor use for 10 minutes, more than twice the expected time, more memory than expected, or so many more processors that it counts for more (ADR 0019). It only flags, and stops nothing.
- **Its look** is that of a calm terminal: a purple and a mint, IBM Plex Mono, square panes, and nothing that moves for its own sake. The typeface comes with kirokiu. A test works out from the stylesheet whether all text can be read, in both themes. It is light or dark as the system is, until a person chooses with the button at the top. The browser keeps that choice, and a small script of our own reads it before anything is painted.

## How it reaches projects
- **Each developer installs it:** `bun install -g github:unreliable-mirrors/kirokiu`, then `kirokiu setup`.
- **`kirokiu setup`** shows each change and asks before making it: a Claude Code hook, and the bridge if the older queue's folder is there. In projects with a `kirokiu.json` the hook gives the rules to each session and subagent that starts, and stops a heavy command outside kirokiu. Other projects aren't concerned. With `--all-projects` it is one line in the user's `~/.claude/CLAUDE.md` that gives the rules, in every project ([ADR 0022](decisions/0022-a-project-joins-with-its-kirokiu-json.md)). `--undo` takes back only these. The line and the hook lead to copies in `~/.kirokiu/`, which the service renews when it starts ([ADR 0013](decisions/0013-how-setup-changes-a-computer.md)).
- **`kirokiu.json` in a repo** makes the project take part, and lists its heavy commands for the hook: `{ "heavy": ["bun run test:slow"] }`. Options behind one make no difference, a name or a file does, and ` *` at its end stands for anything. The hook lets through what it can't read, and everything if it fails.
- **A launcher in each repo,** a script of about 10 lines that never changes: on CI it runs the command directly; otherwise it calls `kirokiu`; and if that isn't installed it fails and says how to install it. On macOS and Linux it becomes `kirokiu`, so that ending it by force ends the run.
