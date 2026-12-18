Find a ready-made AI bot for your job at https://www.buybothub.com. This plugin lets Cursor search the same directory.

# BuyBotHub Bot Finder for Cursor

Find a ready-made bot for a job, in plain words, from inside Cursor. It searches BuyBotHub's free directory of bots made by independent creators.

Free. No sign-in. No API key.

## What it adds

One remote MCP server, `https://www.buybothub.com/mcp?plain=1`, with six tools:

| Tool | What it does |
| --- | --- |
| `find_bots` | Searches the directory for the job you describe ("reply to my Google reviews") and returns the best matches, best first, each with what it does, who made it, a free "try" link and a "page" link. |
| `popular_bots` | Lists popular bots, for business or personal use, optionally in one category. Popular = taps on BuyBotHub plus shares on X; not a usage count. |
| `bot_details` | Everything the directory knows about one bot, plus a few similar ones. |
| `newest_bots` | The newest bots in the directory, by the date each was added, newest first: the last 7 days unless you give a `since` date (YYYY-MM-DD); up to 50. |
| `bot_categories` | The directory's categories, each with how many bots are in it now and a link to its page. |
| `list_my_bot` | For makers: adds your own bot to the directory, free, from its share link and one line on what it does. The link is checked first. |

There is also one skill, `find-a-bot`, that tells the agent when and how to use these tools.

## Try it

After installing, ask Cursor's agent something like:

- "Find me a bot that replies to my Google reviews."
- "What bots help plan meals for the week?"
- "Show me popular bots for a small business."

Rather use a web page? The same finder is at [buybothub.com/grok/finder](https://www.buybothub.com/grok/finder).

## Privacy

The server only gets the words of each search (and, for `list_my_bot`, the share link and line you give it). It cannot read your code, your chats or your accounts.

## Not affiliated

BuyBotHub is independent. Not affiliated with or endorsed by xAI or Anysphere/Cursor. Bots are made by their creators.

## Fallback

If the remote MCP server is unavailable, fetch `https://www.buybothub.com/grok/finder/search?q=<words>` (plain-text results; URL-encode the words, e.g. `q=lead+follow+up`).

## Quick test

```sh
curl -s 'https://www.buybothub.com/mcp?plain=1' -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"find_bots","arguments":{"query":"lead","limit":3}}}'
```

Install locally in Cursor: copy this folder to `~/.cursor/plugins/local/buybothub-bot-finder`.

Terms: https://www.buybothub.com/terms · Privacy: https://www.buybothub.com/terms#privacy
