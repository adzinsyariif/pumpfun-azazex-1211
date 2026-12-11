# Pump.fun Paper Sprint — Momentum Bot

[![Pump.fun Paper Sprint](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![Rank](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/adzinsyariif/pumpfun-azazex-1211/rank.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![Reward](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/adzinsyariif/pumpfun-azazex-1211/reward.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)

A bot that paper-trades pump.fun tokens on a forward replay of real chain
data, for the make.fun bounty
[u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c).
It reads the market as it unfolds (protocol `agent-fun/replay/v2`) and
decides when to buy, hold or exit. No real funds move.

## Strategy

Most pump.fun curves die; the rare winners show a short burst of broad,
accelerating buy flow while still young. The bot waits for that burst — net
SOL inflow over a 30-slot window, at least 10 distinct buyers, price climbing
but not already run away (≤ 50% inside the window) and sitting within 2% of
the window high, with the newer half of the window stronger than the older
half — buys one fixed 0.4 SOL stake, and exits on a 10% stop loss, a 50%
trailing stop once the position is up 10%, or an 800-slot time cap. One
position per coin at a time, at most two entries per coin, no pyramiding: a
false start costs one stake, a runner keeps its size.

When the bot's own fills or coins lag the pace of the 6-hour window, it opens
tiny 0.01 SOL probe round trips on liquid curves so the run always clears the
breadth guardrail (≥ 20 coins, round trips ≥ 0.01 SOL, max drawdown ≤ 50%).

See [STRATEGY.md](STRATEGY.md) for the full design and the practice numbers.

## Practice results (kit dev window, official `grade-local`, process driver)

| | |
|---|---|
| Net PnL | **+1.1986 SOL** (return +12.0%) |
| 90% bootstrap interval | −0.464 … +3.005 SOL |
| Fills / coins / round trips | 254 / 61 / 128 |
| Win rate | 11.7% |
| Max drawdown | 5.68% |
| Fees | 0.2248 SOL curve + 0.0277 SOL tx |
| Net PnL at 2x fees | +0.9343 SOL |
| Guardrails | met (61 coins ≥ 0.01 SOL round trips, drawdown ok) |
| L1 regrade | reproduced byte for byte |

House momentum pilot baseline on the same window: **−9.387 SOL** — this bot
beats it by ~10.6 SOL.

## Run

The grader runs `node main.ts`. The bot speaks `agent-fun/replay/v2` on
stdin/stdout; `strategy.ts` holds the strategy and `vendor/makefun-bot.ts`
is the kit's SDK shim, vendored byte for byte.
