---
name: translate-listing
description: Translate an Etsy listing into one or more languages, with title, description and 13 tags written the way buyers in that language search. Use when a seller asks to translate a listing or wants German, French, Spanish, Italian, Dutch, Polish, Portuguese, Japanese or another language version.
---

# Translate a listing

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading your shop languages and sending translations are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Get the text

Pasted text, or an Etsy listing read once with `etsy_get_listing`. Use the complete description. Up to three languages in one answer; do more in turns.

## Translate

Follow the [translation rules](../../references/translation-rules.md). In short: keep every fact, write natural sentences, and choose tags by meaning, not word by word.

You write the translation. Do not call `translate_listing`: that tool uses the seller's MakeBox AI allowance and sends the result to Etsy at once, without this review. If the seller asks for it by name, call `quote_translation` first and tell them both things.

## Answer

For each language, ready to paste: title, tags on one line, full description. Then in the seller's language, two or three lines on choices they cannot see, such as a tag that is not literal or a size left in inches. Then show the result in [the window](../../references/window.md) if this app can.

## Send

1. Check with `list_shop_languages` that the language is on, once per conversation.
2. Name the listing, its state and the language. Say that this replaces the current version in that language, and that buyers see it at once if the listing is active. Ask for a clear yes for each language.
3. To let the seller keep an earlier translation, offer to read it first with `etsy_get_listing_translation`. It needs the `shop_id` that `etsy_get_listing` returned.
4. `set_listing_translation` sends straight to Etsy and has no confirm step of its own, so never call it before the yes. Pass the Etsy listing ID, the language code from the list, title, description and exactly 13 tags. Fewer than 13 good tags: leave the tags out and say so.
5. Read it back once with `etsy_get_listing_translation`. Say it is sent only when the text matches. If unclear, do not send again by yourself.
