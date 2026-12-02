---
name: watchlist-scan
description: Scan one of the user's watchlists through the official charting MCP server and show one table of every symbol with price, change, volume and chosen indicators. Use when the user asks to "scan my watchlist", "how's my list looking" or similar. Readings only.
---

# Watchlist scan

## Calls (3)

1. `list_watchlists` to find the watchlist. If the user didn't name one, use the first and say which.
2. `get_watchlist` with its id to get the symbols.
3. `get_symbol_data_batch` for up to 50 of those symbols in one call. Ask for these columns: last price, daily change %, volume, relative volume, RSI, and the 50 and 200 day moving averages.

If a column name is rejected, call `get_screener_columns` once to find the right names, then write them into the "Column names that work" section below so later scans skip that call. Column names are settings, not market data, so saving them is fine.

## What to write back

One table, sorted by daily change, largest move first:

| Symbol | Price | Change % | Rel. volume | RSI | vs 50D | vs 200D |

Under it, at most three lines naming anything unusual: very high relative volume, RSI above 70 or below 30, or price crossing a long moving average.

## Rules

- Readings only. No buy or sell calls.
- Don't save the table or the prices to files.

## Column names that work

(Filled in after the first successful scan.)
