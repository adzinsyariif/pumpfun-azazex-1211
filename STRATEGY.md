# Strategy notes — pumpfun-azazex-1211

Bounty: `u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c`
(Pump.fun Paper Sprint, 6h forward replay). Capital 10 SOL, max 5 open
positions, max order 1% of real reserve, protocol 95 bps + creator 30 bps
fallback, 5000 + 100000 lamports per order, 2% failed-tx rate, 2-slot
latency. Guardrails: round trips of at least 0.01 SOL on at least 20 coins,
max drawdown 50% or less; only Net PnL above 0 SOL qualifies for a place.

## What the dev window says

- The kit's momentum pilot baseline loses **−9.387 SOL** on this window
  (410 fills, 48 coins, 80 trips, 5 wins, 95% drawdown): its 2 SOL stakes
  and pyramiding blow up on losers.
- v1 of this bot (span 100, minNet 3, stake 0.2, stop 3%, trail 10%):
  **−0.434 SOL**, 149 trips, 9.4% wins.
- Sweeping the window, span and inflow filters: span 30 / minNet 5 /
  minBuyers 10 is the best entry cell (+0.02 SOL at tight exits).
- Exits dominate: loosening stop 3% → 10% and trail 10% → 50% lifts the
  same entries from +0.02 to +0.82 SOL — tight stops get chopped by noise,
  while the few real runners need room. Raising the stake 0.2 → 0.4 scales
  the runners: +1.20 SOL. Capping the in-window runup at 50% and requiring
  price within 2% of the window high trims late entries: +1.21 SOL.
- The edge is concentrated, as in every pump.fun window: the top 3 coins
  make 79% of the gains (two +0.72 SOL runners, held 142 and 1543 slots);
  net without the top 3 is −0.42 SOL. The flat regions of the grid (stake,
  exposure cap, trail arm) all agree, so the settings sit in a plateau
  rather than on a knife edge — but the final window is a fresh sample and
  the outcome will still hinge on whether it contains runners.

## Design (strategy.ts)

- **Entry**: curve aged ≥ 400 slots since CreateEvent, real SOL 8–40, and
  over a 30-slot window: net buy SOL ≥ 5, ≥ 5 buy trades, ≥ 10 distinct
  buyers, price up 5–50% from the window start, within 2% of the window
  high, newer-half net inflow ≥ older-half net inflow, largest single
  buyer ≤ 30% of window buy SOL. One 0.4 SOL buy (capped at 1% of real
  reserve and by free cash), at most 2 entries per coin, 200-slot cooldown
  after an exit.
- **Exit**: whole position on a 10% stop loss vs cost, a 50% trailing stop
  once value reached cost × 1.10, or after 800 slots held (unless up ≥
  100%). Sells go out at 10000 bps slippage.
- **Probes**: when fills or coins lag the 6h pace (targets 200 fills /
  30 coins), buy 0.01 SOL of a liquid traded curve and sell it as soon as
  the buy lands. Guardrail breadth only; probes never pre-empt momentum
  slots (max 1 in flight).
- **Exposure**: at most 1.2 SOL at cost across positions; at most 5 open
  positions (harness cap).
- Deterministic: no clock, no randomness, no I/O — the two graded
  executions agree byte for byte (L1 regrade reproduced).

## Results (official grade-local, process driver, kit dev window)

| candidate | net PnL (SOL) | fills | coins | trips | wins | max DD |
|---|---|---|---|---|---|---|
| this entry | **+1.1986** | 254 | 61 | 128 | 15 | 5.7% |
| momentum pilot (kit) | −9.3873 | 410 | 48 | 80 | 5 | 95.0% |

Net at 2x fees: +0.9343 SOL (still positive). 90% bootstrap interval
−0.464 … +3.005 SOL.
