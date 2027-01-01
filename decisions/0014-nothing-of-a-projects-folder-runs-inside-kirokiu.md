# 0014. Nothing of a project's folder runs inside kirokiu

- **Status:** Accepted
- **Date:** 2027-01-01
- **Amends:** 0013

## Context
As built in unreliable-mirrors/kirokiu#13. Kirokiu is a program for Bun, and Bun 1.5.0 uses files of the folder that it is started in, which is the project's. Each was tried out:

- **`.env`:** its settings get into the environment.
- **`bunfig.toml`:** a `preload` runs code, `[define]` and `[loader]` change what the program means, and a broken file stops it.
- **`tsconfig.json`,** also from a folder above: with `"paths": { "*": ... }` Bun runs a file of the project instead of kirokiu.

## Options considered
- **A second Bun in between,** started from kirokiu's own folder: 49 ms more for each run on a busy computer, and one more link that a tool can kill. The first Bun would need the same protection.
- **A compiled program:** the fastest, but 163 MB for each system, and nothing builds it when it is installed from GitHub.
- **Flags that have Bun read empty files instead.** They cost no time that could be measured. But there is one first line for all systems, and the empty file has another name on Windows.

## Decision
**Flags,** in the first line of `src/cli.ts`, and by `aloneFlags` for the service, its step and the hook. The line names the empty file twice: macOS stops reading at `#` and `env` on Linux at `\c`, and on Windows Bun takes the last of two equal flags.

## Consequences
- The command that kirokiu runs still uses the files of its folder, as without kirokiu.
- A broken `package.json` still makes Bun print an error, but kirokiu works. No flag against it was found.
- `BUN_OPTIONS` and `BUN_INSPECT_PRELOAD` still run code in kirokiu. They come from the environment of the caller, not from the project.
- The line needs an `env` that knows `-S`, as before. By its source that of BusyBox, as on Alpine, doesn't.
- It rests on how systems and Bun read the line. The tests call the installed command on all three systems, and would show a change.
- The entry of the hook has the same flags. `doctor` reports one without them, and `kirokiu setup` puts it right.
