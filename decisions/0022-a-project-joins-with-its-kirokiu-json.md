# 0022. A project joins with its kirokiu.json

- **Status:** Accepted
- **Date:** 2027-01-02
- **Amends:** 0013

## Context
As built in unreliable-mirrors/kirokiu#21. Setup imported the rules in the user's `CLAUDE.md`, so agents had to follow them in every project, also in those that never chose kirokiu. They also say to stop if kirokiu doesn't work, so a fault in it could hold up work anywhere.

## Options considered
- **The import for every project,** as before.
- **The import, with a condition at the top of the rules:** every agent still reads them, and has to judge whether they are meant.
- **The hook gives the rules** when a session or a subagent starts in a project that has joined.

## Decision
- **By default kirokiu concerns only projects with a `kirokiu.json`.** The hook of ADR 0013 is called for `SessionStart` and `SubagentStart` too, and gives the rules there. Elsewhere it says nothing, and the user's `CLAUDE.md` isn't touched.
- **`kirokiu setup --all-projects`** is the import as before, without those two. `kirokiu setup` changes it back. Which one is set can be seen from the files, and is written nowhere else.
- **Commands are stopped only where a `kirokiu.json` lists them,** with both.
- **What gives the rules is added before the other is removed,** so a "no" in between leaves agents with them.
- **An agent that starts in a folder above** gets the rules if a project right below has joined, with the names of those that have. The user's own folder and the root of a disk are left out.

## Consequences
- With the default, heavy work of other projects runs outside the queue. Kirokiu only sees that less memory is free.
- An agent that goes to such a project later doesn't get the rules. It only meets the guard, which names `kirokiu sop`.
- `{ "heavy": [] }` is enough to join. A file with mistakes counts too.
- A worktree takes part only if the file is committed.
- An older setup stays as it is until `kirokiu setup` is called again.
- **The trial that ADR 0013 left open is done:** with the import, a new session and its subagent had the rules. A subagent of a session that was open before setup hadn't, so open sessions have to be started again.
- With the hook, sessions and subagents followed the rules in a project that had joined, and in others didn't have them. The hook came from the settings of one call, not yet from those of the user.
- Not tried: a session that is resumed or compacted, which may have the rules twice, and the kinds Explore and Plan, which get them by Claude Code's documentation.
