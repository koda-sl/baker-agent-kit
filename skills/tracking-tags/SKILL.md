---
name: tracking-tags
description: "Use when the person wants to add, check or change a pixel or analytics tag on their landing pages: Meta pixel, Google Analytics, Google Ads, LinkedIn, TikTok, Clarity and others."
version: 1.1.0
license: MIT
compatibility: "Needs Baker's MCP server (https://mcp.withbaker.com/mcp) connected and signed in."
metadata:
  author: Baker
  homepage: https://withbaker.com/mcp
  hermes:
    tags: [baker, marketing, ads]
    category: marketing
  openclaw:
    homepage: https://withbaker.com/mcp
---

> The tools named here come from Baker's MCP server, https://mcp.withbaker.com/mcp. Connect it in this app and sign in through the app's own sign-in; never paste a password, token or key into the conversation.

# Tracking tags on the landing pages

The pixels and scripts Baker adds to the person's landing pages: Meta pixel, Google Analytics, Google Ads, LinkedIn Insight, TikTok, X, Clarity, Hotjar and more. Read working-with-baker first.

## Look first
- tags.list shows every tag on the pages, with what this conversation prepares, each with its ref and fields.
- Never add a second copy of a pixel: a tag listed with loadedElsewhereBy, or a platform the pages' own Tag Manager already fires (firedByTheirTagManager), is already there, and a second copy counts every visit twice. Tell the person instead.

## Prepare
- tags.create({ type, config }) adds one: a Meta pixel is type "meta" with config { pixelId }. The id comes from the person or the platform (Meta's Events Manager); never guess one.
- tags.update({ ref, config }) changes only the fields given; tags.delete({ ref }) removes one. tags.draft.list shows what this conversation prepared, tags.unstage takes one back.
- If a tag comes back with a warning that the pages already load another of its platform, ask the person which to keep before going on; tags.unstage takes the new one back.
- A secret field (any access token or API secret: Meta's or TikTok's accessToken for server-side events, Google Analytics' apiSecret) takes only a key the person saved in Baker, written in lowercase as {{credential:meta_capi}}: baker.credentials.list has the names. Never ask for a key in this conversation, never offer to take one ("send me the token") and never pass one: if it isn't saved, make a setup link that asks for it (credentials: [{ label, hosts, name }]), give the person its url, and use its placeholder once they have pasted it.
- A Google Ads, LinkedIn or X tag that sends conversions through the person's connection takes the connection's id as oauthProviderId (and Google Ads' account as customerAccountId): read it from baker.mcp.connected.list. Not connected yet: a setup link with connect: ["google-ads"] (or "linkedin", "x-ads").

## After publishing
Publishing adds the tag to the landing pages, which takes a few minutes. A pixel reports visits, not conversions: a Meta Lead from a Baker Form fires from the Form's submit step. Ask for it in the Form's build brief (the build tool: "on submit, send a Lead to the Meta pixel <its ref>"), with the tag's ref from tags.list.
