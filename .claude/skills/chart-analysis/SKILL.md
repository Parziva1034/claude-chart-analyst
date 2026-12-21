---
name: chart-analysis
description: Read one symbol on one timeframe through the official charting MCP server and describe what the chart shows (trend, recent highs and lows, indicator readings, what to watch). Use when the user asks "what's BTC doing on the 4H", "analyse AAPL daily" or similar. Gives readings only, never buy or sell calls.
---

# Chart analysis

The user names a symbol and, usually, a timeframe. Default to the daily if they don't say.

## Calls (2 to 3)

1. If the symbol isn't already in `EXCHANGE:TICKER` form (for example `BINANCE:BTCUSDT`, `NASDAQ:AAPL`), call `search_symbols` once and confirm the listing with the user when it's ambiguous.
2. `get_technicals_rating` for the symbol and timeframe.
3. `get_ohlcv` for the same symbol and timeframe, about the last 150 bars. That's enough for recent structure, and keeps the fetch small.

## What to write back

Short, plain, in this order:

- **Price and trend:** where price is against the 20, 50 and 200 moving averages, and whether the recent bars make higher or lower highs and lows.
- **Levels:** the two or three clearest recent highs and lows from the bars, with prices.
- **Indicators:** RSI, MACD and ADX readings from the snapshot, each in one line saying what the reading means.
- **What to watch:** the level or reading that would change the picture.

End with: "These are readings to look at. The decision is yours."

## Rules

- Give readings only. No buy, sell, entry, stop or target calls, and nothing that feeds a bot or an order.
- Keep the fetched data in the conversation. Don't save it to files.
