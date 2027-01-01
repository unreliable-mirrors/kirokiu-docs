# 0019. A run that uses far more processors counts for what it uses

- **Status:** Accepted
- **Date:** 2027-01-01
- **Amends:** 0003

## Context
As built in unreliable-mirrors/kirokiu#17. A run counted for the processors expected of it for as long as it ran. If it used many more, others still started on processors that were in use. With memory that can't happen, as what is free is measured before each start.

## Options considered
In 10 made-up days, where 673 hours were waited before and 2.5% of the runs were slowed by more than a quarter:

- **It counts for what it uses as soon as that is more:** 885 hours and 0.3%. That is more waiting than by the older rule of fixed places (852), as many runs use a little more than expected, and then four of 4 no longer fit on 16.
- **Only above 1.5 times what was expected:** 683 hours and 0.3%. Where 1 in 10 runs uses 3 times as much, 6.3% are slowed, against 4.6% by the first option and 15.5% before.

The made-up days exaggerate what the first option costs. With fractions of processors, and with the 75th percentile expected as in real use, it costs 7% more waiting than before, and the second costs none.

## Decision
**Only above 1.5 times, and then all that it uses,** until it is below 1.25 times. With one line for both ways, a use near it moved the reserved start all the time.

The use is averaged over about 20 s. In six measured runs of a test suite that stayed below 1.3 times what was expected, and over 10 s it reached 1.47.

## Consequences
- Up to 1.5 times what was expected, nobody is held back.
- 3 times as much is noticed after about 14 s, and twice as much after 28. What starts before that stays.
- A long run that stays above the line can hold a big one up until it ends.
- While the use isn't known, as after a restart of the service, a run counts as expected.
- What is learned doesn't change, nor does the database.
- The span rests on one suite on one busy computer with 8 logical processors.
