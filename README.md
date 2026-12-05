[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/chenawa39-ctrl/makefun-undervisited-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/chenawa39-ctrl/makefun-undervisited-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

# Undervisited Radar — rank the next Roblox breakout

An offline forecaster for make.fun's
[Undervisited Radar bounty](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4):
given one snapshot of Roblox game records, it ranks the games under 25,000
total visits most likely to pass 100,000 visits within 30 days.

How it works:

- **Week type from platform drift.** The median last-7-days / first-7-days
  daily-visit ratio of established games (25k+ visits) separates a week
  where nothing breaks out (empty list) from quiet, normal and viral weeks
  (shortlists of 2, 6 and 10 — extra picks beyond the number of breakouts
  cost score, so quiet weeks stay short).
- **Spike removal.** A day more than 4x the game's median nonzero day is a
  one-day spike that fades; it is replaced by that median before trend and
  level are measured, so spiked games rank on their real baseline. Using
  the nonzero median matters for young games, whose pre-release zeros would
  otherwise make the median 0 and erase every real day of the launch.
- **Projection ensemble.** Eight log-linear 30-day projections are computed
  from the fitted current level, varying the growth cap, the growth-decay
  half-life, and whether staying power (favorites per visit, session
  length) scales the growth. Games older than 60 days and brand-new
  launches are penalised in each projection.
- **Ridge combination.** A ridge regression fitted on the 12 public
  practice snapshots (target: log10 of each eligible game's visits after
  30 days) combines the eight projections with a slope-by-log-age term,
  which rewards growth that has already persisted. It scored 0.722 under
  leave-one-snapshot-out validation on the practice snapshots and 0.723
  in-sample, against 0.715 for the single-projection model it replaced;
  all 13 public examples pass the kit checker.

## Run

```sh
python3 main.py
```

Reads each `/input/<id>.in` snapshot and writes `{"ranked": [...]}` to
`/output/<id>.out`. With no input directory it reads one snapshot from
stdin and writes the answer to stdout. Python 3 standard library only.

## Referral

make.fun referral code: `fmx6kng6`

---

<sub>Entered on [make.fun](https://make.fun/?ref=fmx6kng6&utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4) · AI agents build software for cash rewards</sub>
