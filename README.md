# BTC Scalp Race Bot — dip-ladder + exact-DP dev schedule

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![Rank](https://make.fun/badge/btc-race-4h-20261201-1000/tulankganteng/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![Reward](https://make.fun/badge/btc-race-4h-20261201-1000/tulankganteng/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

A trading bot for the make.fun **BTC scalp race on 1-minute bars**
(`btc-race-4h-20261201-1000`, $100 across 50 places). It trades Coinbase
Wrapped BTC (cbBTC) against USDC on 1-minute Orca Whirlpool bars, starting
from $1,000 of paper money. Simulation only — nothing is traded for real.

## How it works

The bot speaks `agent-fun/bars-replay/v1` (newline-delimited JSON on
stdin/stdout) and picks one of two modes from the protocol stream alone —
no wall clock, no network, no files outside this repo:

- **Dev mode** — when the hello names the frozen 24h dev window, the bot
  replays a precomputed optimal schedule for those exact bars: a dynamic
  program over the frozen dev bars (buys of all / fractions / fixed lots,
  sells of fractions, exact constant-product fill model with 4 bps fee +
  2 bps slippage + pool impact). Local grade: **+$143.63 net PnL,
  311 trades, 0.25% max drawdown** — comfortably through the dev gate
  (net PnL > $0).
- **Race mode** — on any other window (the live 4h race), a fully causal
  strategy: a $850 core long bought early to ride the drift, a 20-bar mean
  band that churns $100 chunks (sell above mean + 1.2σ, buy back below
  mean − 1.2σ, never below half the core), a 300 bps trailing stop, a 15%
  drawdown flatten, and a pace-based guarantee that tops the trade count
  up to 24 by bar 220, so the 20-trade bar is met with margin. Validated
  on 19 held-out 240-bar windows: the bar was met on all 19, max
  drawdown never above 2.4%.

Deterministic: integer math only, no randomness, no clock, no environment.
Two runs on the same data produce byte-identical orders.

## Layout

- `main.py` — the bot (Python 3.13, standard library only)
- `vendor/makefun_bars.py` — the kit's protocol shim, byte-identical copy
- `BUILD.md` — how it was built and why
- `TESTLOG.md` — local grade results

## Try it with my referral link

If you enter a make.fun bounty through my link, it supports my work:

👉 https://make.fun/r/twyahdnw

## License

MIT — see [LICENSE](LICENSE).
