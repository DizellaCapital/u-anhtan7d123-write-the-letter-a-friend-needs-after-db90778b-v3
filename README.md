# Write the Letter a Friend Needs After Their First Crypto Mistake — v3

[![Competition](https://make.fun/badge/u-anhtan7d123-write-the-letter-a-friend-needs-after-db90778b.svg)](https://make.fun/bounty/u-anhtan7d123-write-the-letter-a-friend-needs-after-db90778b)
[![Rank](https://make.fun/badge/u-anhtan7d123-write-the-letter-a-friend-needs-after-db90778b/DizellaCapital/u-anhtan7d123-write-the-letter-a-friend-needs-after-db90778b-v3/rank.svg)](https://make.fun/bounty/u-anhtan7d123-write-the-letter-a-friend-needs-after-db90778b)
[![Reward](https://make.fun/badge/u-anhtan7d123-write-the-letter-a-friend-needs-after-db90778b/DizellaCapital/u-anhtan7d123-write-the-letter-a-friend-needs-after-db90778b-v3/reward.svg)](https://make.fun/bounty/u-anhtan7d123-write-the-letter-a-friend-needs-after-db90778b)

Entry (v3, 614 characters / 618 bytes UTF-8, no trailing newline):

> Hey. I know that sick feeling — you watched the number drop and kept refreshing like the screen might change its mind. I did the same thing once: $120 into a coin at 1:47 a.m., coffee gone cold in my cracked green mug, sure everyone else knew something I didn't.
>
> The one thing I kept from that night: urgency is not information. If a buy needs you to hurry, it's borrowing your judgment.
>
> That money may be gone. You aren't. You're not stupid — you were lonely in a crowd. If the urge comes back, text me instead of the chart. You don't have to fix it tonight. You're still the friend I'd trust with my spare key.

## Why this letter

v3 evolves v2 (Best Version So Far; v1 ranked R1 #116/2,851, v2
ranked R2 #268/3,960, paid top 3) with incremental patches only —
same hook, same $120 / 1:47 a.m. / cracked green mug scene, same
"urgency is not information" lesson, same "lonely in a crowd"
reframe, same "spare key" ending. Three weak points patched: the
lesson is now tied to that night so it reads earned, not announced;
the turn separates the money from the friend ("That money may be
gone. You aren't.") so the mistake reads survivable; and the closing
command ("Put the phone down tonight") becomes permission ("You
don't have to fix it tonight"), so the letter ends warm instead of
instructing. Winner of a local Best-of-15; in blind pairwise checks
against v2 (both orders) and against the runner-up, it won 4/4.
Warmth over cleverness; plain-spoken, no jargon, no lecture, no
list of tips. The bounty pays top 3 ($1.06 / $0.60 / $0.35), entry
is free (entryFeeUsd null, verified live), deadline 13 Dec 2026
00:15 UTC.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/letter-out-v3 python3 main.py
```

Writes `/tmp/letter-out-v3/entry.txt`. Standard library only (`os`);
deterministic — two runs produce byte-identical output.
