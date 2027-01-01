# Standard operating procedure

How we work on kirokiu, the queue for heavy work that agents start on a computer. The rules for those who *use* it are in `kirokiu/SOP.md`.

## Workspace
Two repos side by side in one folder, `kirokiu-project/`, which isn't a repo itself:

- `docs/`: unreliable-mirrors/kirokiu-docs. This page, [the architecture](architecture.md) and the ADRs (`decisions/`).
- `kirokiu/`: unreliable-mirrors/kirokiu. The tool, and the rules that ship with it (`SOP.md`).

On a new computer: clone both under these names, and make a `CLAUDE.md` beside them with the line `@docs/standard-operating-procedure.md`.

**Both repos are public.** Never write the names, paths, logs or numbers of private projects in them, nor in their issues. Say "a game's test suite".

## What kirokiu always is
- **Never in the way.** A bug in kirokiu stops the work of every agent on the computer. Simple and sturdy comes before clever.
- **Nothing heavy runs unqueued without saying so,** and no run is ever lost or started twice.
- **One place for the rules.** A better queue never needs a change in the projects that use it.
- **Windows, macOS and Linux.** What differs is behind one interface, and CI tests all three.
- **Local and private.** It listens only on this computer and sends nothing anywhere.
- **Few dependencies.** Bun has the server, SQLite, the tests and the bundler. Anything more needs a reason in the issue.

## From idea to code
1. Talk it through, and write an ADR for what was decided.
2. Write small issues in the kirokiu repo, one concern each, with "blocked by" links, and list them in the tracking issue in kirokiu-docs.
3. Code only after the go.
4. Report what was built, where it differs from the plan, and the test counts.

## Taking an issue
- Skip any that is labelled `in progress`, assigned to somebody else or blocked by an open issue. Take the lowest number that is free, one at a time.
- Look at it again right before starting. Then assign yourself and add `in progress`.
- When done: close it with a comment that names the commit, remove the label and tick the tracking issue.
- If a subagent builds it: a fresh one for each issue, in its own worktree `wt-<issue>/`. Brief it with the issue, the architecture and the ADRs it names. Remove the worktree once it is merged, never with `--force`.

## ADRs
- Format: `decisions/0000-template.md`. Take the next free number.
- An accepted ADR is amended by a new one, not edited.
- Code that departs from the architecture gets an "as built" ADR, and `architecture.md` is changed with it, so that it always says how things are.

## Commits
- Commit messages and pull requests never mention Claude or any other AI: no `Co-Authored-By`, no session links. Tell subagents the same.
- `git fetch` before each push, and never force-push.

## Code and tests
- **`bun run check`** is everything: typecheck and all tests. It must be green before a push, and CI runs it on the three systems.
- **The scheduler is a pure function** with a clock that is passed in. Every rule of the queue has a test that says it in its name, and a bug in the order begins with a simulation that shows it.
- **Tests never touch the real queue:** each has its own `KIROKIU_HOME` in a temporary folder and its own port.
- **Tests that start processes** use small scripts that sleep, or use a known amount of memory. They stop only what they started, by process id.
- The whole suite stays under a minute, so it is light.
