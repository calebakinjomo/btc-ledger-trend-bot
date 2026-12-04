# BTC Ledger Trend Bot

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/calebakinjomo/btc-ledger-trend-bot/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/calebakinjomo/btc-ledger-trend-bot/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A trading bot for make.fun's **"BTC Ledger: Trade 14 Assets, Keep the Most BTC"** bounty ($50 in USDC).

## Strategy

Buy each of ETH, SOL and RAY once, on its first candle, with 33% of total
holdings each — then hold through the noise and sell everything back to BTC
only if total holdings stay more than 2.5% below their peak for three
line-decisions in a row. No re-entry. See [STRATEGY.md](STRATEGY.md) for
the full reasoning.

## Run

```sh
node main.ts
```

Reads one JSON candle line per 15 minutes per asset on stdin and answers
each line with exactly one JSON decision line on stdout. Node 22 or later,
no dependencies beyond Node builtins, no network, fully deterministic.

## Practice-window result (kit `grade-local`, `--driver process`)

- Score: ~1.0544 BTC (final ~1.0809 BTC, worst drawdown ~2.45%, 3 filled trades)
- House momentum baseline on the same data: ~0.62 (440 trades)
