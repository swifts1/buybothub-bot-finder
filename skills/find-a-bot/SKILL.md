---
name: find-a-bot
description: Find a ready-made bot for a job the user describes, using the BuyBotHub Bot Finder tools. Use when the user asks for a bot, assistant or agent that does something ("a bot that replies to my reviews", "something to plan meals"), wants to see popular bots, or made a bot and wants it listed.
---

# Find a bot

## When to use

- The user wants a bot for a job, in their own words.
- The user asks what bots are popular, for business or personal use.
- The user made a bot and asks to list it on BuyBotHub.

## Instructions

1. For a job, call `find_bots` with the user's own words as `query` (for example "reply to Google reviews"). Add `for: "business"` or `for: "personal"` only if the user said which.
2. Show the top results as the tool gives them: the name, what it does, who made it, and the `try` and `page` links exactly as returned. Do not invent bots, makers, numbers or links.
3. If the user wants more about one bot, call `bot_details` with its `slug`.
4. For "what's out there?", call `popular_bots`. Popular is based on taps and shares, not a usage count; say so if the user asks.
   For "what's new?", call `newest_bots` (optionally with a `since` date). To show the categories with live counts, call `bot_categories`.
5. Only when the user asks to list a bot they made, call `list_my_bot` with its share link and one plain line on what it does. Show the reply as given, including any reason it was turned down.

## Notes

- Free, no sign-in. The tools only read the public directory, except `list_my_bot`, which adds the user's own bot.
- BuyBotHub is independent and not affiliated with xAI or Anysphere/Cursor. Bots are made by their creators.
