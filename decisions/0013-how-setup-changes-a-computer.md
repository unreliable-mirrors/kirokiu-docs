# 0013. How setup changes a computer

- **Status:** Accepted
- **Date:** 2027-01-01

## Context
As built in unreliable-mirrors/kirokiu#9. `kirokiu setup` changes files that belong to the user and that every agent reads, and its hook is called before every shell command. A mistake there is in the way of everybody.

## Options considered
For where the line in `CLAUDE.md` and the hook lead to:
- **The installed package:** its files are gone for a moment during an update, and where they are depends on how it was installed.
- **Copies in `~/.kirokiu/`,** which the service renews when it starts.

For how the hook is called:
- **Through a shell, or through the installed `kirokiu`:** one or two more programs to start before each command.
- **Bun directly, with one file that imports nothing of kirokiu.**

For a command that the hook can't read for sure:
- **Stop it:** sometimes it stops a right one, and agents learn to get around it.
- **Let it through.**

## Decision
- **Copies.** They are known by their names, so undo finds them whatever else was changed around them.
- **Only the one thing changes in a file,** and all else stays byte for byte. The result is read again and compared before it is written, and the file as it was is kept in `backups/`. What can't be changed safely is left alone and named.
- **The hook is started directly,** and if it fails or takes longer than 10 s the command goes ahead.
- **It is a guard against mistakes and no wall.** It rather misses a heavy command than stops a light one. A name or file behind a listed command makes it light, unless the entry ends in ` *`.
- **Without a terminal to ask on, setup changes nothing** unless it gets `--yes`.

## Consequences
- On CI an agent waits 10 to 31 ms more for each shell command, of which Bun itself takes 2 to 22. On a very busy computer it was 120 to 160 ms, with Bun alone at 101.
- It doesn't see what a script starts, aliases, `eval`, `xargs`, `npx`, or a command in a variable.
- If the way the hook is called ever changes, each user has to call `kirokiu setup` again. `doctor` says so.
- A real subagent was stopped by the hook. That one gets the rules through the import in `CLAUDE.md` wasn't seen yet: in the only trial it had none, nor the rest of that file, and the cause isn't known. To be tried for version 0.1.
