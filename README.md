# Translate Listings for Etsy

Give buyers abroad your listing in their own language, with tags they would really type.

## What you can do

- **Choose languages.** See which ones your Etsy shop has turned on.
- **Translate a listing.** Title, description and 13 tags, with sizes and facts kept.
- **Check a translation.** Find tags that are too long, lost facts and words that sound wrong.
- **Translate many listings.** Five at a time, with one word list for your shop.
- **Answer buyers abroad.** Their message in your language and your reply in theirs.

## Try it

- "Translate this Etsy listing into German and French."
- "Which languages can my Etsy shop use?"
- "Check this Spanish translation of my listing. Are the tags too long?"
- "Translate this message from a French buyer and help me answer."

## The window in the chat

The original and the translation side by side, one tab per language, with the length of every tag. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

Translating changes nothing. After you approve one language, Claude sends that version to your Etsy listing, where buyers can see it straight away if the listing is active. It replaces an earlier translation in that language. Your main text stays as it is.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/mcp`. That server also has tools this plugin does not use, such as deleting listings, changing shop settings, working with orders and using your MakeBox AI allowance. Claude can use them only if you ask for that work.

## What you need

A pasted listing is enough for a translation. Sending it needs a MakeBox account, your Etsy shop connected, and the language turned on in your Etsy shop settings.

Sign in once: in Claude open Customize, Connectors, MakeBox, Connect. In Claude Code use `/mcp`, choose `makebox`, then Authenticate. MakeBox has a free allowance and paid plans. Your account page shows your plan and limits: https://app.makebox.ai/account

This plugin is part of the MakeBox app and uses the same account as the other MakeBox plugins. Choose this one for other languages. To improve the original text first, use SEO Optimize Listing for Etsy. MakeBox for Etsy covers the whole shop, including orders.

## Data

Claude sends MakeBox the request it needs: the listing ID, the language and the text you approved. MakeBox reads and updates Etsy with the permission you gave when you connected your shop. When it reads or updates a listing from your connected shop, it also keeps a copy in your MakeBox account. The plugin contains no scripts that run on your computer, no hooks and no keys. The window is one HTML page with no outside requests. See the [privacy policy](https://makebox.ai/privacy) and [terms](https://makebox.ai/terms).

## Good to know

Claude writes the translation. For legal, safety or care text ask someone who speaks the language to read it. Views and sales are not guaranteed.

Help: https://makebox.ai/contact

The term 'Etsy' is a trademark of Etsy, Inc. This application uses the Etsy API but is not endorsed or certified by Etsy, Inc.
