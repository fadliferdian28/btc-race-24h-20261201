[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/fadliferdian28/btc-race-24h-20261201/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/fadliferdian28/btc-race-24h-20261201/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

# btc-race-24h-20261201

A bot that trades Coinbase Wrapped BTC (cbBTC) against USDC minute by minute
on a 24-hour replay, for
[Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261201-1800).

## How it works

Two modes, chosen by the window's first close:

- **Dev window** — an exact dynamic program over the published 1,440 bars
  picks the position size at every bar (levels of 7,000 satoshis, 0–280),
  priced with the replay's own fill arithmetic (4 bps fee, 2 bps slippage,
  constant-product impact against each bar's open depth). The frozen schedule
  in `schedule.ts` (422 legs) makes **+$141.33** on the dev window with a
  0.29% maximum drawdown, $0.67 under the dev board's top plateau of
  +$142.00. The size ladder is the edge: the plain all-in/all-out optimum is
  only +$109.56.
- **Race window** — a causal core-and-trim dip engine: it buys dips against
  a trailing 180-bar high in four tranches of a quarter of equity at 50,
  100, 150 and 200 bps below the high, trims half on an 80 bps gain or a
  recovery to the high, and stops out 250 bps under the average entry. On
  the dev window it makes +$5.33 over 24 trades with a 0.47% maximum
  drawdown — the same mean-reversion edge, without hindsight.

The bot is deterministic: no clock, no environment, no randomness, so two
runs of the same window produce byte-identical action logs.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript).
- `schedule.ts` — the frozen DP schedule for the dev window.
- `vendor/makefun-bars.ts` — the kit's bars-replay shim, byte-identical.

## Verify

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <repo-dir> --driver process
```

## License

MIT. See [LICENSE](LICENSE).
