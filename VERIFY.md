# Verify

Run from the repo root. Each line must pass before a change is reported done.

1. **Desktop control never appears:** `grep -rniE "9222|remote-debugging|chrome-remote-interface|devtools|cdp|tv_launch|tv_health" . --exclude-dir=.git --exclude=VERIFY.md` prints nothing.
2. **TradingView is named only where the official server is named.** `grep -rni tradingview . --exclude-dir=.git --exclude=VERIFY.md` lists lines only in README.md, and each one is the intro, the requirements, the setup steps (the `claude mcp add` line and the sign-in step), a pointer to TradingView's MCP terms, or the disclaimer.
3. **The setup command matches TradingView's docs.** The README's line `claude mcp add --transport http mcp-tradingview https://mcp.tradingview.com/mcp` is the same as the "Claude Code" section of https://www.tradingview.com/mcp/docs.
4. **The skills are well formed.** Every `.claude/skills/*/SKILL.md` starts with frontmatter holding `name` and `description`, and every tool it names appears in the docs' tools reference.
5. **End to end (needs a paid TradingView login).** After setup and `/mcp` sign-in, `watchlist-scan` returns a table for a real watchlist.
