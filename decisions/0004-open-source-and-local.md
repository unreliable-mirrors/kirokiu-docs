# 0004. Open source, and everything stays on the computer

- **Status:** Accepted
- **Date:** 2027-01-01

## Context
Anybody who lets several agents work on one computer has this problem, not only we.

## Options considered
- **Private, only for our projects:** could count on our tools and folders.
- **Open source:** has to work on all three systems and explain itself.

## Decision
- Both repos are public, and the tool has the MIT license.
- Nothing of our own projects is in the code or the docs. What is special for a project is in its own `kirokiu.json`.
- No telemetry and no account. The service listens on this computer only.

## Consequences
- Windows, macOS and Linux are tested from the beginning.
- Whoever writes an issue or a log excerpt here checks that it has nothing private.
