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
- Read analytics.events.list for page and Form events, analytics.plan.get for the agreed journeys and conversions, and analytics.sends.list for destinations and outcomes.
- leadRoutes.list shows where each lead form's leads go today.

## Conversions and sends
- Use analytics.plan.set with plan to prepare the whole plan. With wireConversions, check which events will start or stop counting. Use only events returned by analytics.events.list.
- Use analytics.sends.set to prepare server-side delivery, such as a lead to Meta or a sale to Google Ads. Choose a tag with a saved server key. See tracking-tags and connections if the person still needs to set it up.
- Never send the same event to a platform twice: if the pages' tag or their Tag Manager already reports it, say so instead.
- analytics.unstage takes back a send or a counted conversion this conversation prepared.

## Leads
- Use leadRoutes.fields.list to see what the lead form asks. Use leadRoutes.preview to see what the destination would receive, with contact details masked. Preview before you prepare.
- leadRoutes.set sends every new lead of one form to one destination (a sheet, HubSpot, a CRM, a webhook) from when the person publishes; leadRoutes.map changes what an existing route sends; leadRoutes.remove stops one. A destination not connected yet is a setup link first.

## Publish
They all go through the publish review with the rest, and nothing is sent until the person publishes.
