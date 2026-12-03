# Scale-Out Momentum v2 — design notes

How v2 was chosen, and what it does on the race window that v1 did not.

## The v1 baseline (measured, exact grader, process driver)

- Net PnL +$3.39, 28 trades, sharpe 0.0177, sortino 0.0304, max drawdown
  0.40%, win rate 70%, fees $5.03 on $8.42 gross.
- Fees ate 60% of gross. At fee x2 the entry goes to -$1.64 net.
- The window is quiet and choppy: total drift only +15 to +133 bps per
  symbol, and 9 of the 24 hours (bars 840-1385) produced no signal at all.

## What the order log showed

- 10 round trips: 8 on NVDAX, 2 on TSLAX; QQQX and SPYX never fired.
- The last trip entered at bar 1386 and was stopped out 9 bars later for
  about -$2.60 — almost the whole final-hour loss of -$2.61. A position
  opened in the last hour has no time to play out.
- Most trips exited in two sells: one scale-out leg, then the rest on the
  trailing stop or the momentum fade one bar later, near the peak.

## Changes in v2 (each measured alone before it was kept)

1. No new entries from bar 1380 on (final hour of the 1440-bar window).
   Alone: net +$3.39 -> +$5.99, sharpe 0.0177 -> 0.0320, trades 28 -> 26.
2. First scale-out leg at +70 bps (momentum) / +60 bps (dip), from +60/+50.
   The leg then triggers near the move's peak instead of halfway up it.
   Combined with (1) and 50% sizing: net +$23.10, sharpe 0.0568.
3. 50% of equity per entry (the per-symbol weight cap), from 25%.
   Drawdown stays at 0.54% (limit 25%), so the extra size buys net PnL
   without buying proportional volatility. At fee x2 v2 still nets +$15.95.

## Variants that were tried and rejected

- Stricter momentum entries (140 bps): net negative, trades fell to 18.
- Wider trailing stops (120/100 bps): net up but trades fell under 20.
- 5-bar cooldown: extra re-entries were losers (net $18.49 -> $13.46).
- Looser momentum entries (100 bps): more trades (25) but worse entries
  (net $18.49 -> $11.47).
- 45% sizing: slightly below 50% (net $20.52 vs $23.10).
- First leg at +75/+65 bps: trades fell to 19, below the bar.

## Final dev-window grade (exact grader, reproduced 3x identical)

- Net PnL +$23.10, 21 trades, sharpe 0.0568, sortino 0.109, max drawdown
  0.54%, fees $7.10, win rate 100% (7 of 7 trips profitable).
- Guardrails met: >= 20 trades, drawdown <= 25%, compliant.
- Fee x2 sensitivity: still +$15.95 net.

## Race-window caveats

- 21 trades on dev is only 1 above the 20-trade bar. The dev window had a
  9-hour dead zone; the race window is a different 24 hours, so its trade
  count is not guaranteed. If the race window is as quiet as dev, the entry
  is close to the bar; if it is busier, the same rules trade more.
- The edge is concentrated in NVDAX momentum (18 of 21 dev trades). If
  NVDAX goes quiet in the race window and TSLAX does not compensate, the
  trade count is the binding risk, not drawdown.
- No parameter was tuned to a single bar: the cutoff is a whole final hour,
  the leg levels are round numbers, and sizing sits at the weight cap.
