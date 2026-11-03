---
name: find-a-bot
description: Use when the user wants a ready-made bot or assistant for a job (e.g. lead follow-up, meeting notes, review replies), asks what bots exist, or wants details on one listed on BuyBotHub.
---

# Find a bot (BuyBotHub Bot Finder)

Server: https://www.buybothub.com/mcp?plain=1

Independent. Not affiliated with or endorsed by xAI.

1. Call `find_bots` with the job in the user's own words (`query`), optional `for` (`business`|`personal`), `limit` 3-5.
2. For "what's out there?" use `popular_bots`; for one bot's details use `bot_details`.
3. Show names, one-line descriptions and the links exactly as returned. If any result is ever marked featured, say so.
4. Never invent bots or links. If nothing fits, say so and link https://www.buybothub.com/grok/bots.
5. Fallback: if the remote MCP tools are unavailable, fetch `https://www.buybothub.com/grok/finder/search?q=<words>` (URL-encoded) and use only the bots and links it returns.
