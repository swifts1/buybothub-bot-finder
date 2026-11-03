# BuyBotHub Bot Finder

Independent. Not affiliated with or endorsed by xAI.

Package name: `buybothub-bot-finder`.

Agent Plugin that connects to BuyBotHub's public, read-only MCP server at
**https://www.buybothub.com/mcp?plain=1** (streamable HTTP, stateless, no auth, CORS `*`).

Tools (served remotely): `find_bots {query, for?, limit?}`, `popular_bots {for?, category?, ...}`, `bot_details {slug}`.
Search covers the full BuyBotHub directory.
"Try it free" links go through buybothub.com/grok/try/<slug>, which counts the tap and redirects.

Logo: https://www.buybothub.com/brand/buybothub-icon-512.png

Terms: https://www.buybothub.com/terms · Privacy: https://www.buybothub.com/terms#privacy

Always use the `?plain=1` address (the plain `/mcp` address is the site's own variant and shows Featured placements). Tool titles as served on `?plain=1`: find_bots "Find bots for a job", popular_bots "Popular bots", bot_details "One bot's details". In checks on Oct 26, 2026 it returned no Featured results and no prices.

## Fallback
If the remote MCP server is unavailable, fetch `https://www.buybothub.com/grok/finder/search?q=<words>` (plain-text results; URL-encode the words, e.g. `q=lead+follow+up`).

## Files
- `plugin.json`, `mcp.json` (points at the remote URL), `skills/find-a-bot/SKILL.md`

## Quick test
```sh
curl -s 'https://www.buybothub.com/mcp?plain=1' -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"find_bots","arguments":{"query":"lead","limit":3}}}'
```
Install locally in Cursor: copy this folder to `~/.cursor/plugins/local/buybothub-bot-finder`.
In Grok Bot: "Add a custom MCP server called buybothub-bot-finder at https://www.buybothub.com/mcp?plain=1".
