[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/Sakti69/stocks-race-24h-20261202-0400-v2/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/Sakti69/stocks-race-24h-20261202-0400-v2/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

# Scale-Out Momentum v2 — stocks-race-24h-20261202-0400

Revision of the
[Scale-Out Momentum](https://github.com/Sakti69/stocks-race-24h-20261202-0400)
entry for the make.fun competition **"Race a tokenized stock trading bot
live for 24 hours"** (stocks-race-24h-20261202-0400). A bot that trades four
tokenized US stocks (NVDAX, QQQX, SPYX, TSLAX) minute by minute on on-chain
prices, with $1,000 of paper money. Simulation only — nothing is traded for
real.

## What changed from v1 (and why)

v1 graded net **+$3.39**, 28 trades, sharpe 0.0177 on the dev window, with
fees of $5.03 eating 60% of its $8.42 gross. Three changes, each measured
alone on the exact grader before it was kept:

1. **No new entries in the final hour** (bar 1380 of 1440). v1's last trip
   entered at bar 1386 and was stopped out nine bars later for about
   −$2.60 — a position opened that late has no time to play out.
2. **First scale-out leg at +70 bps (momentum) / +60 bps (dip)** instead of
   +60 / +50. The leg then triggers near the move's peak and the rest exits
   on the trailing stop / fade one bar later.
3. **50% of equity per entry** (the per-symbol weight cap) instead of 25%.
   Dev-window drawdown stays tiny (0.54%), so the extra size buys net PnL
   without buying proportional volatility.

Variants that did NOT make it: stricter momentum entries (140 bps) went net
negative; wider trailing stops cut the trade count under the 20-trade bar;
a 5-bar cooldown added losing re-entries; 45% sizing scored slightly below
50%.

## Strategy

Two arms, long only, 50% of equity per entry, all decisions in exact integer
math on 1-minute closes:

- **Momentum arm** — buy when a symbol's 60-bar return tops +110 bps and its
  15-bar return is positive.
- **Dip arm** — buy when a symbol's 30-bar return is below −80 bps and its
  10-bar return has turned positive (a washout bounce).
- **Exits scale out** — sell 1/3 at +70 bps (momentum) / +60 bps (dip) over
  cost, another 1/3 at twice that, and the rest on a trailing stop 80 bps
  (momentum) / 60 bps (dip) below the position's peak value, or, for
  momentum positions, when the 60-bar return fades below −20 bps. A 10-bar
  cooldown follows every full exit. No entries in the final hour.

A full round trip costs about 42 bps in fees, slippage and impact, so every
arm only fires on moves far larger than that.

## Dev-window grade (local, exact grader, reproduced twice)

- Net PnL **+$23.10** on the published 24-hour dev window (v1: +$3.39)
- **21 trades** (gate: ≥ 20), max drawdown **0.54%**, fees $7.10,
  win rate **100%**, sharpe 0.0568 (v1: 0.0177), sortino 0.109
- Cost sensitivity (fees ×2): still **+$15.95** net (v1: −$1.64)
- Guardrails met (≥ 20 trades, drawdown ≤ 25%)

## Files

- `main.py` — the bot (Python 3.13, standard library only)
- `vendor/makefun_bars.py` — byte-identical copy of the kit's Python SDK shim

## Grade locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

## License

MIT — see `LICENSE`.
