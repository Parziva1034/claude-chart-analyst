# Claude Chart Analyst

Claude Code skills for reading your charts, scanning a watchlist, building indicators and backtesting strategies. They run on TradingView's official MCP server, so Claude works through the connection TradingView provides and signs in as you.

> **December 2026:** this replaces an older repo of mine. It uses only the official MCP server, inside its terms.

## What you need

- **Claude Code**, installed and running.
- **A paid TradingView plan.** The official MCP server refuses free and trial accounts.
- **Enough daily calls.** Every tool call counts against your plan's daily limit. At the time of writing that's 10 calls a day on Essential, 20 on Plus, 50 on Premium and 500 on Ultimate. The AI subscription raises any plan to 500 a day. Each skill below says roughly how many calls it uses.

## Set it up

Paste this into Claude Code:

```
Set up Claude Chart Analyst for me.
1. Clone https://github.com/jackson-video-resources/claude-chart-analyst to ~/claude-chart-analyst.
2. Copy every folder inside ~/claude-chart-analyst/skills into ~/.claude/skills/ (make the folder if it's missing).
3. Run: claude mcp add --scope user --transport http mcp-tradingview https://mcp.tradingview.com/mcp
4. Tell me to restart Claude Code, then run /mcp, choose the server and sign in with my TradingView account in the browser. Wait until I say I'm signed in.
5. Then run the watchlist-scan skill on my first watchlist so I can see it working.
```

If your AI client has a setting that keeps your chats out of model training, turn it on. TradingView's MCP terms ask for that while the server is connected.

## The skills

| Skill | What it does | Calls, roughly |
|---|---|---|
| `chart-analysis` | Reads one symbol on one timeframe: trend, recent highs and lows, indicator readings, what to watch | 2 to 3 |
| `watchlist-scan` | One table of every symbol in a watchlist: price, change, volume and the indicators you pick | 3 |
| `morning-brief` | What moved overnight in your watchlist, what's on today's economic calendar, and the headlines behind the biggest movers | 5 to 7 |
| `pine-develop` | Writes an indicator or strategy with you, checks it compiles, and saves it to your account when you say so | 1 per check |
| `strategy-backtest` | Backtests a saved strategy on a symbol and timeframe and explains the report in plain words | 1 per run |

Every skill gives you readings to look at. None of them tells you to buy or sell, and none of them trades. That keeps them inside the official server's rule that its data is for viewing, not for machines to act on.

## Rules these skills follow

- **Read first.** Anything that changes your account, like creating a watchlist, alert or script, waits for you to say yes. Changes made through the MCP count as done by you.
- **Fetch only what the question needs.** No bulk downloads and no saving market data to files.
- **Keep it to yourself.** The data is for your own analysis. It doesn't go into posts, newsletters, signal groups or other products.

Read TradingView's MCP terms for yourself at https://www.tradingview.com/mcp/docs before you start. They're short.

## Licence and disclaimer

MIT, see `LICENSE`.

Uses TradingView's official MCP server. Not affiliated with or endorsed by TradingView, Inc. Follow TradingView's Terms of Use. Nothing here is financial advice.
