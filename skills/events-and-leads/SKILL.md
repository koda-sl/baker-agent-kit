---
name: events-and-leads
description: "Use when the person wants to count a conversion, send leads or sales to Meta, Google Ads or another platform from Baker's servers, or send a lead form's leads to a sheet, HubSpot, a CRM or a webhook."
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

# Conversions, sends and leads

What the company counts as a conversion, which platforms hear about it from Baker's servers, and where the leads of its lead forms go. Read working-with-baker first.

## Look first
- analytics.events shows the events the pages and Forms raise; analytics.plan without arguments shows the agreed plan (journeys, which events count as conversions); analytics.sends shows where each event is sent and how it did.
- leadRoutes.list shows where each lead form's leads go today.

## Conversions and sends
- analytics.plan with plan prepares the whole plan; wireConversions counts every conversion it lists. Build it from what analytics.events shows, never from events the company doesn't raise.
- analytics.sends with set sends an event to a platform from Baker's servers (a lead to Meta, a sale to Google Ads). It names a tag of that platform whose server key is saved: no tag, or no key, is a tracking tag to add or a setup link for the key (the tracking-tags and connections guides).
- Never send the same event to a platform twice: if the pages' tag or their Tag Manager already reports it, say so instead.
- analytics.unstage takes back a send or a counted conversion this conversation prepared.

## Leads
- leadRoutes.fields shows what a lead form asks; leadRoutes.preview shows what a destination would receive, contact details masked, and sends nothing. Preview before you prepare.
- leadRoutes.set sends every new lead of one form to one destination (a sheet, HubSpot, a CRM, a webhook) from when the person publishes; leadRoutes.map changes what an existing route sends; leadRoutes.remove stops one. A destination not connected yet is a setup link first.

## Publish
They all go through the publish review with the rest, and nothing is sent until the person publishes.
