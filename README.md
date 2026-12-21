# Claude Chart Analyst

Claude Code skills for reading your charts, scanning a watchlist, building indicators and backtesting strategies. They run on TradingView's official MCP server, so Claude works through the connection TradingView provides and signs in as you.

> **December 2026:** this replaces an older repo of mine. It uses only the official MCP server, inside its terms.

## What you need

- **Claude Code**, installed and running.
- **A paid TradingView plan.** The official MCP server refuses free and trial accounts.
- **Enough daily calls.** Every tool call counts against your plan's daily limit. At the time of writing that's 10 calls a day on Essential, 20 on Plus, 50 on Premium and 500 on Ultimate. The AI subscription raises any plan to 500 a day. Each skill below says roughly how many calls it uses.

## Set it up

Everything runs from one folder. The skills and the TradingView connection load only when you start Claude Code inside it, and the folder's settings stop Claude reading or changing anything outside it.

You need Claude Code v2.1.314 or later for the folder lock. Run `claude update` first.

Run these yourself in a terminal:

```
git clone https://github.com/Parziva1034/claude-chart-analyst ~/claude-chart-analyst
cd ~/claude-chart-analyst
claude mcp add --transport http mcp-tradingview https://mcp.tradingview.com/mcp
claude
```

The `claude mcp add` line uses local scope, so the server is tied to this folder only.

When Claude Code starts:

1. Accept the trust prompt. It lists the folder's settings so you can check them.
2. Run `/mcp`, choose `mcp-tradingview` and sign in with your TradingView account in the browser.
3. While you're in `/mcp`, turn off any other servers listed there for this folder.
4. Ask "scan my watchlist" to see it working.

If your AI client has a setting that keeps your chats out of model training, turn it on. TradingView's MCP terms ask for that while the server is connected.

## What the folder lock does

`.claude/settings.json` in this repo:

- Blocks Claude's file tools from reading or writing anything outside this folder.
- Removes the shell, file editing and web tools entirely. The skills only need the TradingView server and the chat.
- Leaves TradingView tool calls to ask you each time, unless you approve one with "don't ask again".

To loosen any of this, edit that file. Personal skills in `~/.claude/skills/` and servers you added at user scope still load in every folder, so keep those empty or check `/mcp`.

## The skills

| Skill | What it does | Calls, roughly |
|---|---|---|
| `chart-analysis` | Reads one symbol on one timeframe: trend, recent highs and lows, indicator readings, what to watch | 2 to 3 |
| `watchlist-scan` | One table of every symbol in a watchlist: price, change, volume and the indicators you pick | 3 |
| `morning-brief` | What moved overnight in your watchlist, what's on today's economic calendar, and the headlines behind the biggest movers | 5 to 7 |
| `pine-develop` | Writes an indicator or strategy with you, checks it compiles, and saves it to your account when you say so | 1 per check |
| `strategy-backtest` | Backtests a saved strategy on a symbol and timeframe and explains the report in plain words | 1 per run |

The skills live in `.claude/skills/`. Every skill gives you readings to look at. None of them tells you to buy or sell, and none of them trades. That keeps them inside the official server's rule that its data is for viewing, not for machines to act on.

## Rules these skills follow

- **Read first.** Anything that changes your account, like creating a watchlist, alert or script, waits for you to say yes. Changes made through the MCP count as done by you.
- **Fetch only what the question needs.** No bulk downloads and no saving market data to files.
- **Keep it to yourself.** The data is for your own analysis. It doesn't go into posts, newsletters, signal groups or other products.

Read TradingView's MCP terms for yourself at https://www.tradingview.com/mcp/docs before you start. They're short.

## Licence and disclaimer

MIT, see `LICENSE`.

Uses TradingView's official MCP server. Not affiliated with or endorsed by TradingView, Inc. Follow TradingView's Terms of Use. Nothing here is financial advice.
