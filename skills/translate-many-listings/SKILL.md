---
name: translate-many-listings
description: Translate several Etsy listings into one language, with the same words used throughout, and send each after approval. Use when a seller wants to translate a section, a list of listings or the whole shop.
---

# Translate many listings

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading your shop languages and sending translations are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Choose

One language at a time. Up to five listings in one answer, then the next five. Start with the listings the seller names. If they do not know, ask which ones buyers abroad already order; do not guess.

Signed in: check once with `list_shop_languages` that the language is on. Find the listings with `list_listings`, then read the full texts once with `etsy_get_listings_by_listing_ids`.

To skip listings that already have a translation, `etsy_get_listing_translation` needs one read for each listing. Do it only for the five in hand.

## A word list first

Before the first translation make a short list of 10 to 20 words that come back: the product, material, colours, care, "made to order", the form of address. Show it, let the seller correct it, then use it in every listing. Keep it in the chat for the next group.

## Translate

You write the translations, with the [translation rules](../../references/translation-rules.md). Same facts, natural sentences, tags by meaning. Similar products need different titles, as in the original.

A long text that all listings share, such as shipping or care, is translated once and used again word for word.

`translate_listing` uses the seller's MakeBox AI allowance, sends the result to Etsy without this review, and needs the MakeBox `id` from `list_listings` with `live: false`. Only if the seller asks for that way: `quote_translation` with `listing_count` first, tell them the cost, and get a yes to both.

## Answer

For each listing: title, tags, full description, ready to paste. Then a table: listing, characters in the title, tags over 20 characters (must be none), questions. Then show the result in [the window](../../references/window.md) if this app can.

## Send

As in [translate-listing](../translate-listing/SKILL.md): name the listings and the language, say that an earlier version is replaced and buyers see it at once on active listings. One yes can cover the group if it names every listing. Send one, read it back, then the rest. Report each as sent only when the text matches.

Not signed in: translate pasted listings and give the text to copy.
