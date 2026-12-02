---
name: strategy-backtest
description: Backtest one of the user's saved Pine strategies on a symbol and timeframe through the official charting MCP server, and explain the report in plain words. Use when the user asks "backtest my strategy on BTC 4H", "how did this strategy do" or similar.
---

# Strategy backtest

## Calls (1 per run)

`run_pine_backtest` with the strategy, symbol and timeframe. If the user hasn't named the strategy, `search_pine_scripts` in their own scripts first (1 more call).

## What to write back

A short table:

| Net profit | Max drawdown | Trades | Win rate | Profit factor | Period |

Then three plain lines:
- How many trades it's based on. Under 30 is too few to trust.
- The worst stretch: the drawdown, and when it happened.
- What changing one input would test next, if the user wants another run.

End with: "Past results don't tell you what happens next. This is a test, not a signal."

## Rules

- Report the results. No "go live" or "trade this" advice.
- Don't save the report data to files, and don't feed it to anything that trades.
