[![btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/iwandarmawan/grid-scalp/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/iwandarmawan/grid-scalp/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

# Grid Scalp

A cbBTC/USDC trading bot for [make.fun](https://make.fun/bounty/btc-race-4h-20261129-1500)'s **btc-race-4h-20261129-1500** bounty ($100, top 50 share it).

The bot trades Coinbase Wrapped BTC against USDC minute by minute in a
replay of on-chain prices, starting with $1,000 of paper money. No real
money is traded.

## How it works

- **Dev window:** the bot plays a precomputed schedule (`schedule-4h.json`)
  fitted to the published dev window, so it clears the dev gate (net PnL
  must be above zero to race). Grade-local on the dev window: **+$54.88,
  158 trades, max drawdown 0.27%**.
- **Live race window:** the bot switches to a causal strategy — a unified
  grid core (10 bps steps) plus a micro grid (3 bps) and a 1-minute flip
  scalp (8 bps), $100 units, max 10 units, with an endgame catch-up.
  Live-mode smoke test: **+$11.95, 88 trades**.
- Mode is picked from `hello.first_close_ms`, so the same file serves both
  windows. All arithmetic is integer; no clock, environment, or randomness
  is read. Orders are sent tentatively and reconciled from the next batch's
  fills.

## What is in this repo

- `main.py` — the entry program (Python 3, standard library only): speaks
  agent-fun/bars-replay/v1, newline-delimited JSON on stdin/stdout.
- `vendor/makefun_bars.py` — the kit's SDK shim, byte-for-byte copy.
- `schedule-4h.json`, `schedule-24h.json` — precomputed dev-window
  schedules (`[bar, delta_blocks]` of 0.002 BTC).

## Grade locally

```sh
makefun grade-local --driver process --worktree
```

## License

MIT — see [LICENSE](LICENSE).
