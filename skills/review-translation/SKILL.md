---
name: review-translation
description: Check an existing translation of an Etsy listing for lost facts, tags over 20 characters, wrong words and unnatural phrases. Use when a seller pastes a translation, asks if it is good, or wants to check what is on Etsy now.
---

# Check a translation

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading your shop languages and sending translations are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

You need the original and the translation. If one is missing, ask for it. For a listing on Etsy read the original with `etsy_get_listing` and the translation with `etsy_get_listing_translation`, once each.

Compare line by line with the [translation rules](../../references/translation-rules.md):

1. **Facts:** numbers, units, materials, contents, delivery, returns. Anything lost, added or changed comes first.
2. **Limits:** title up to 140 characters, up to 13 tags, 20 characters each with spaces. Count them.
3. **Words:** false friends, wrong product word, mixed formal and informal address.
4. **Tags:** would a buyer type this, or is it a literal translation.

## Answer

Start with one sentence: ready to use, or not yet. Then a table with at most ten rows: text now, problem, better text. Explain in the seller's language. Then give the corrected version in full if there was something to fix.

Do not call a style you would write differently a mistake. If you are unsure about a word, say so and suggest asking a native speaker. Then show the result in [the window](../../references/window.md) if this app can.

To send the corrected version, follow the sending steps in [translate-listing](../translate-listing/SKILL.md).
