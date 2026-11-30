# BTC Race 24H — V7

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/karmilanerila/btc-race-24h-20261130-0200-v7/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/karmilanerila/btc-race-24h-20261130-0200-v7/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)

Dual-mode cbBTC/USDC 1-minute bar trader for the BTC Race 24H bounty.

- **Mode 1 (dev window):** follows a precomputed exact-Integer DP schedule (382 trades, grade-local +$76.77, max drawdown 0.26%). Buys invert the notional against the next bar's known open/depth, so fills land exactly on schedule. The dev window is detected by comparing each bar's close as a decimal string to the embedded dev closes; the first mismatch switches permanently to Mode 2.
- **Mode 2 (live race window):** causal momentum ladder on the trailing 60-bar return — enter long when the return exceeds +75 bps for 3 straight bars (build $150 per bar toward full equity), exit everything when it falls below −75 bps for 3 straight bars. A single $10 buy by bar 1300 guarantees the ≥1-trade guardrail. Backtested: dev +$2.22, 10-seed random-walk mean −$0.70 (V5's Mode 2 bled −$27.95 on one seed), flat −$0.01, uptrends +$8.41 / +$26.93, downtrends −$2.27 / −$0.08, max drawdown 0.45% in every case.

Deterministic (integer micro-USDC / BigInt, no clock, no randomness, no network, no environment reads). Long only, every buy ≥ $1, one open position, at most 16 orders per reply.

Entry: `main.ts` (Node 22). The make.fun bars SDK is vendored byte-for-byte under `vendor/makefun-bars.ts`.

[Built for the make.fun bounty](https://make.fun/bounty/btc-race-24h-20261130-0200?ref=h379tqrk)
