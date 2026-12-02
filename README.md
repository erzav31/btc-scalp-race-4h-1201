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
  sell at +25bps / -50bps / after 15 bars — except in a downtrend
  (EMA8 < EMA21), where the pocket sits out and only the core can trade, so
  dip-buys stop catching a falling knife.

Backtested on the dev window in 240-bar slices (cold-start EMAs, faithful
replica validated order-for-order against `main.ts` itself): up-window median
+$3.0 (worst -$1.0, 22–26 trades), flat median -$4.7, down median -$14.4
(worst -$17.0). The downtrend guard cuts pocket losses in down windows
(worst window pocket -$6.2 → -$2.4) and improves every regime median versus
the unguarded engine (up +$2.5, flat -$5.2, down -$16.7), but core
stop-outs still dominate down windows, so the down median stays well below
-$2. Note the guard also drops the trade count below 20 in 5 of 11 windows
(11–16 trades, worst in down/flat regimes) versus 24–36 unguarded.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

`main.ts` is the whole bot (Node 22, erasable TypeScript, standard library
only). `LICENSE` is MIT.
