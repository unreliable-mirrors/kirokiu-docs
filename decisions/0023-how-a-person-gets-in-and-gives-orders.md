# 0023. How a person gets in and gives orders

- **Status:** Accepted
- **Date:** 2027-01-02
- **Amends:** 0001, 0004

## Context
As built in unreliable-mirrors/kirokiu#11. The dashboard can stop the work of others, so no website, no other program in the browser and no command of an agent may do that through it. The first design let `kirokiu open` pass the token to the browser.

## Options considered
- **The token in the address or in a cookie:** it opens everything, and an address stays in the history of the browser. Browsers also send a cookie for 127.0.0.1 to every other port there.
- **A ticket for one browser,** and things made from the token that open only the dashboard.

## Decision
- **`kirokiu open` gets a ticket** that lets in one browser, once, within 2 minutes. The browser never gets the token.
- **The browser then has two things:** a cookie that no script can read, and a key that the page keeps. Files need the cookie, and the connection needs both. Neither opens anything that commands use.
- **A person's orders go only over the page's WebSocket.** The token gives no way to them, so there is no command for it either.
- **Stop** asks the run's own runner to end it, as SIGTERM does, and its caller gets 143. Kirokiu doesn't use force for it. Of a `hold` only the turn is taken back: the work goes on, as it isn't kirokiu's.
- **The pause is a file,** `paused`, in kirokiu's folder, so it holds over a restart. `queue`, `doctor` and the page say so. What runs goes on.

## Consequences
- After each restart of the service the browser has to be let in again with `kirokiu open`.
- It is no wall against programs of the same user, which can read `service.json` and ask for a ticket.
- A run that started before kirokiu had a dashboard can't be stopped there. The page says that it was asked and is still there.
- A page lists the first 200 that wait, and `kirokiu queue` all.
- Tried in Chrome and, by the tests, in WebKit. Not in Firefox, Safari itself, or on a Linux desktop.
