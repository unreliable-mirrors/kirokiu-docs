# 0002. The command stays a child of whoever asked for it

- **Status:** Accepted
- **Date:** 2027-01-01

## Context
Either the service starts the commands, or the caller's own `kirokiu run` does.

## Options considered
- **The service starts them:** a run survives its caller, but also goes on when nobody wants it any more. The service would need the caller's whole environment, and would be a program that runs anything it is sent.
- **The caller does:** environment, folder, output and exit code are right by themselves, and stopping the caller stops the run.

## Decision
`kirokiu run` starts the command, and the service only grants turns. Stopping the runner in any way stops the whole process tree.

## Consequences
- The service can restart while commands run.
- An agent that is stopped loses its run, as before kirokiu. So agents start heavy runs in the background.
- Ending a whole tree differs between systems, and is tried out first.
