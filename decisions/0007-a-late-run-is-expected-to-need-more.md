# 0007. A late run is expected to need more

- **Status:** Accepted
- **Date:** 2027-01-01
- **Amends:** 0003

## Context
As built in unreliable-mirrors/kirokiu#3. The first design said of the reserved start: "Once the moment has passed, nobody passes any more." But when a run takes longer than expected, that stops the whole queue until it ends. A new run of 2 hours that counts as 10 minutes would hold everybody up for 1 hour and 50 minutes, with most of the computer empty.

In simulated days with a run every 5 minutes (seeds 1 to 20), all runs together waited 2250 hours by that rule, 1629 hours by the older queue's fixed places, and 1181 hours by the rule below.

## Options considered
- **As designed:** simple, but worse than the older queue.
- **Keep the moment, and let others pass a late run freely:** the one in front could wait for ever.
- **Expect a late run to need more,** and work the moment out again each time as if those that passed weren't there.

## Decision
- A run that takes longer than expected is expected to need another quarter of the time it took so far. The quarter was the best of four variants, and was then checked with seeds that it wasn't chosen by.
- Two facts are kept with the runs: when one got the reservation, and whether one passed a run that had it. The moment itself isn't kept. So those that passed never move it, and a service that restarts can go on.
- A run that is `--alone` or moved to the front takes the reservation over. Who had it comes right after them.
- With less than 1 GiB really free nothing starts, even if nothing runs.

## Consequences
- With seeds 1 to 10, runs wait 673 hours in all against 852 by the older rule, and less on 8 of the 10 days. The days are made up, so real ones may differ.
- Nearly all of that is won by `--long` runs: 46 minutes on average against 281. Ordinary ones wait longer than before: small ones 5 minutes against 3, big ones 39 against 2. In return memory never ran out, which it did on 4 of the 10 days by the older rule.
- `--alone` still comes before everybody, so many of them in a row hold up the rest.
- On a computer that never has 1 GiB free, nothing would start. What counts as free has to include what the system can take back.
