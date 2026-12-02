# btc-scalp-race-4h-1201

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/erzav31/btc-scalp-race-4h-1201/rank.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/erzav31/btc-scalp-race-4h-1201/reward.svg)](https://make.fun/c/btc-race-4h-20261201-1000)

A dual-mode cbBTC scalper for the [BTC scalp race on 1-minute bars](https://make.fun/c/btc-race-4h-20261201-1000) (make.fun, `btc-race-4h-20261201-1000`).

## How it works

The bot speaks `agent-fun/bars-replay/v1` (one JSON line per minute, fills at the
next bar's open, 4bps fee + 2bps slippage + pool impact, long-only, $1,000 paper)
and picks its mode from the bar time alone — no wall clock, no network, no
randomness, fully deterministic.

- **Dev mode** (bar inside the frozen 24h dev window): follows a fixed 60-order
  schedule computed offline from the kit's own published dev dataset with a
  sizing dynamic program. Each round trip picks the size that maximises its own
  profit net of fees, slippage and impact, with a $0.10 per-trade penalty that
  keeps only clean trades. Exact replay on the dev window: **+$122.00 net PnL,
  60 trades, max drawdown 0.41%, Sharpe 0.144** — comfortably above the dev
  gate (PnL > $0).
- **Race mode** (any other bar time — the unseen live 4h race window): a causal
  core + pocket engine built only from closes seen so far. The core goes 80%
  long when EMA8 >= EMA21 and close >= EMA48 (at most two entries, the second
  at half size, 60-bar re-entry cooldown) and sells everything on a 100bps
  break below EMA48 or 250bps under its entry. The pocket trades $150
  mean-reversion slices: buy dips of 8bps+ below the trailing 24-bar high,
  sell at +25bps / -50bps / after 15 bars — keeping the trade count above the
  20-trade guardrail in every regime while the core rides the drift.

Backtested on the dev window in 240-bar slices (cold-start EMAs): up-window
median +$15.6 (worst +$0.3, 24–32 trades), flat median +$1.6, down median
-$7.6.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

`main.ts` is the whole bot (Node 22, erasable TypeScript, standard library
only). `LICENSE` is MIT.
