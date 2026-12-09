[![make.fun · u-pad1221-the-funniest-lazy-one-liner-f1153ad7](https://make.fun/badge/u-pad1221-the-funniest-lazy-one-liner-f1153ad7.svg)](https://make.fun/bounty/u-pad1221-the-funniest-lazy-one-liner-f1153ad7?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-funniest-lazy-one-liner-f1153ad7)
[![rank](https://make.fun/badge/u-pad1221-the-funniest-lazy-one-liner-f1153ad7/Akhmad045/lazy-one-liner-20261209/rank.svg)](https://make.fun/bounty/u-pad1221-the-funniest-lazy-one-liner-f1153ad7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-funniest-lazy-one-liner-f1153ad7)
[![reward](https://make.fun/badge/u-pad1221-the-funniest-lazy-one-liner-f1153ad7/Akhmad045/lazy-one-liner-20261209/reward.svg)](https://make.fun/bounty/u-pad1221-the-funniest-lazy-one-liner-f1153ad7?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-funniest-lazy-one-liner-f1153ad7)

Entry for the [make.fun bounty](https://make.fun/bounty/u-pad1221-the-funniest-lazy-one-liner-f1153ad7)
`u-pad1221-the-funniest-lazy-one-liner-f1153ad7`: one joke, a single
line about being lazy, no longer than 200 characters. Referral code:
`4g7knchf`.

## The line

> I once walked to the gym, looked at the door, and decided the walk counted.

A real scene with a twist in the second half: the speaker did the
hard part — walked there — then talked himself out of the last step
by declaring the walk itself the workout. 75 characters, 15 words,
likably lazy rather than try-hard. Twelve variants were drafted and
pairwise-compared against the judge brief (a concrete scene with a
second-half twist beats a quip, a familiar gag, or a longer setup
for a smaller payoff); the full list and the comparison are in the
header comment of `main.py`.

## How it works

`main.py` (standard library only, deterministic, no network) writes
the line to `/output/entry.txt` with no trailing newline:

```sh
python3 main.py --self-test --dest /tmp/entry.txt
```

The self-test checks the gate: one line, 1–200 characters, no
trailing newline, and prints the character/byte counts and sha256 of
the output.
