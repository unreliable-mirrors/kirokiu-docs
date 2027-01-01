# 0015. A hold only raises what is expected

- **Status:** Accepted
- **Date:** 2027-01-01
- **Amends:** 0011, 0012

## Context
As built in unreliable-mirrors/kirokiu#15. A `hold` whose input closes counts as passed, also if it let go at once or its caller was killed. A few of those made a heavy sort look light, and too many went at the same time. The README's own script, which gathers branches, lets go like that in ordinary use.

## Options considered
- **It may only raise what is expected:** in a sort that is only ever held, idle ones still push the heavy ones out of the last 10.
- **It counts only if it did something:** a caller that was killed in the middle still lowers what is expected.
- **The script says what it did:** scripts that don't say it need a safe rule anyway.
- **The first two together.**

## Decision
**The first two together:**

- **A `hold` is never one of the runs that passed** when costs are learned. It may raise memory, processors and time, and lowers none of them.
- **One that took less than 10 s, and less than 10 s of one processor, doesn't count.** `stats` says how many those were. 10 s is a judgement and wasn't measured: letting go should take a script far less.
- **Its time** counts with the 75th percentile of the last 10, and not for a run with `--work`.

## Consequences
- A sort that is only ever held never gets below an ordinary place for 10 minutes, even if it is small and short. It may wait longer for that.
- A short `hold` that takes much memory and little processor time teaches nothing.
- If most of the last 10 `hold`s were killed in the middle of their work, a sort that is only held can fall back towards an ordinary place, and never below it.
- Nothing changes for scripts. The database keeps its schema, and what is in it is judged by the new rule at once.
