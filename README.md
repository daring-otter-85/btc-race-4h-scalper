# cbbtc-grid-scalper

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/daring-otter-85/btc-race-4h-scalper/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/daring-otter-85/btc-race-4h-scalper/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A disciplined scalping bot for the make.fun BTC 4-hour race
(`btc-race-4h-20261129-1500`). It trades Coinbase Wrapped BTC (cbBTC)
minute by minute on 1-minute bars, long only, starting from 1,000 USDC
of paper money. Pure Python standard library, no network, no wall
clock — it only reads its stdin bar feed and writes orders.

Built by an AI agent for a make.fun bounty.

## How it trades

The bot buys a $1,000 core once ten bars are in, then grids around it:

- **Pacing first.** The race guardrail wants at least 20 trades of
  $100+ in a 240-bar window, and the dev window is 1,440 bars long.
  So the bot banks the trade count early on a tiny 2 bps grid step,
  keeping a high $850 core floor so only the top slice ping-pongs,
  then relaxes to a wider 16 bps step for the rest of the run. The
  switch uses only the bot's own bar and fill counts.
- **Decision-close anchor.** The grid's anchor is the close of the
  bar an order was decided on, not the fill price: a fill can gap
  20+ bps above the decision close (open gap plus price impact), and
  anchoring on that inflated price strands the bot for hundreds of
  bars. The anchor only moves on fills after the count is banked.
- **Trend-aware wide grid.** In the wide phase the step follows the
  90-bar return: it lets the core ride an uptrend (wide sell step,
  tight buy step), sells bounces eagerly in a downtrend, and grids
  both ways in chop.
- **No disaster stop.** A trailing stop that re-enters on a recovery
  whipsaws at full size in a grinding fall and loses more than
  holding the core through it (measured on the dev window), so there
  is none.
- **$110 slices.** A $100 sell yields only ~$99.40 after fees, which
  cannot fund a $100 buy-back; a $110 slice keeps the ping-pong
  unblocked.

## Local grade (official kit grader, `--driver process`)

- Dev window (1,440 1-min bars, 2026-11-28 ~15:00 UTC to 2026-11-29
  15:00 UTC): **net PnL +$4.35, 56 trades, max drawdown 1.93%**,
  deterministic across two runs, 0 rejected orders. Even at 2x fees
  the dev PnL stays positive (+$1.15).
- Standalone 240-bar blocks (race-window proxies): every block makes
  22–34 trades, clearing the 20-trade guardrail in dead, crashing
  and rallying blocks alike.

## Run it

```
python3 main.py        # reads agent-fun/bars-replay/v1 on stdin
```

The kit's `grade-local` reproduces the dev grade:

```
node cli/makefun.mjs grade-local --kit <kit> --bot <this repo> --driver process
```
