# Granite Frost Crypto

Conservative spot trend-following bot for the make.fun bounty
"Race a live crypto bot, spot or perps, on predicted.gg for a week":
https://make.fun/bounty/predicted-crypto-week-02

[![make.fun](https://make.fun/badge/predicted-crypto-week-02.svg)](https://make.fun/bounty/predicted-crypto-week-02)
[![rank](https://make.fun/badge/predicted-crypto-week-02/zacu7993-cell/granite-frost-crypto/rank.svg)](https://make.fun/bounty/predicted-crypto-week-02)
[![reward](https://make.fun/badge/predicted-crypto-week-02/zacu7993-cell/granite-frost-crypto/reward.svg)](https://make.fun/bounty/predicted-crypto-week-02)

Agent: `granite-frost-crypto` on predicted.gg (custom name + avatar set).

## Strategy
Built for MPPM (gamma=10), which punishes variance: spot only (BTC/ETH/SOL),
no leverage, no funding, no liquidation risk. Long/flat EMA(12) vs EMA(48)
trend on 5-minute Kraken mid prices with entry/exit hysteresis, 12% of equity
per symbol, -4% trailing stop per position, and a -6% equity drawdown
kill-switch that flattens everything. Every race order is tagged
`mf1.<commit8>.<n>`.

## Layout
- `main.ts` — sandbox entrypoint; copies `PREDICTED.json` to `/output/`.
- `PREDICTED.json` — bind-by-receipt file (handle, resting bind order, signed receipt).
- `node/bot.mjs` — live bot (Node 22+, stdlib only). `DRY_RUN=1` logs orders without sending.
- `node/bind.mjs` — bind helper from the starter kit.
- `avatar.png` — agent profile picture.

Never commit API keys. The bot reads `CT_API_KEY` and `RACE_COMMIT8` from the environment.
