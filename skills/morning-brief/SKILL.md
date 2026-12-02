---
name: morning-brief
description: A short morning read of the user's watchlist through the official charting MCP server. What moved, what's on today's economic calendar, and the headlines behind the biggest movers. Use when the user says "morning brief", "what happened overnight" or similar. Readings only, no bias calls.
---

# Morning brief

## Calls (5 to 7)

1. `list_watchlists`, then `get_watchlist` for the watchlist the user names (or the first one).
2. `get_symbol_data_batch` for its symbols: last price, daily change %, relative volume, RSI.
3. `get_economic_calendar` for today, high-importance events only, in the countries and currencies that match the watchlist.
4. `get_news` for the two or three symbols that moved most. Use `get_news_story` only if the user asks for the detail of one headline.

On a plan with 10 calls a day, this brief uses most of them. Say so the first time.

## What to write back

- **Moved most:** the three biggest moves up and down, with change % and relative volume.
- **Today's calendar:** each high-importance event with its time in the user's timezone.
- **Behind the moves:** one headline per big mover, with source and time.
- **Readings worth a look:** anything with RSI above 70 or below 30, or relative volume above 2.

No "bullish" or "bearish" call and no plan for the day. Those are the user's to make.

## Rules

- Readings only. Nothing here feeds a bot, an alert that trades, or an order.
- Don't save the brief or its data to files.
- Keep it to the user. It isn't for posting, newsletters or signal groups.
