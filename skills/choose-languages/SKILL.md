---
name: choose-languages
description: Show which languages an Etsy shop has turned on and help choose which to translate into first. Use when a seller asks about Etsy languages, selling abroad, or where to start with translations.
---

# Choose languages

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading your shop languages and sending translations are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Signed in with a shop: call `list_shop_languages` once. It reads Etsy. It returns the codes only, so ask which one is the main language if you need it. An empty list means Etsy did not answer; say so and do not guess.

Only languages turned on in the shop can be sent. To add one, the seller opens Etsy Shop Manager, Settings, Languages and translations. Menu names can differ. MakeBox cannot turn it on.

Not signed in: explain the same step and offer to translate pasted text into any language they name.

## Which first

Use the seller's own facts: where orders or messages already come from, and where they deliver. If you know neither, ask one question. Do not name a "best market" and do not quote market figures you do not have.

Etsy can show its own machine translation when a seller gives none. A version you wrote and checked replaces it for that language. Say this only as general information.

## Answer

The languages that are on, one suggestion to start with and the reason, and the next step: name a listing to translate. Do not translate the whole shop by yourself.
