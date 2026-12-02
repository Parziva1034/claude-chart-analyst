---
name: pine-develop
description: Write or fix a Pine Script indicator or strategy with the user, check it compiles through the official charting MCP server, and save it to their account only when they say so. Use when the user asks to build, change or debug an indicator or strategy script.
---

# Pine develop

## Steps

1. Agree in plain words what the script should do: inputs, what it plots or when a strategy enters and exits. If they're editing an existing script, `search_pine_scripts` finds it and `get_pine_script_source` loads it (2 calls).
2. Write the code in the conversation.
3. `validate_pine_script` on it (1 call per check). Fix every error, and the warnings that matter, then check again.
4. Ask before saving. On a yes, use `create_pine_script` for a new script or `update_pine_script` for the user's own existing one. Nothing gets published.
5. To see the output, `run_pine_indicator` on a symbol and timeframe the user picks (1 call), and describe the values.

## Rules

- Saving changes the user's account, so ask first every time.
- Only edit the user's own scripts. Other people's published scripts are for reading.
- A strategy script is for backtesting and viewing. Don't wire it to alerts or webhooks that place orders.
