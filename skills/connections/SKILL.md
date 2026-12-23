---
name: connections
description: "Use when something needs the person's own sign-in or key: connecting Google Ads, Meta, LinkedIn, Google Analytics, HubSpot or another platform, saving a tool's API key, or checking what the company has connected."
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

# Connecting platforms and keys

Everything Baker reaches on the person's behalf: ad accounts, Google Analytics, Tag Manager, a CRM, a store, and the API keys of tools Baker has no connection for. Read working-with-baker first.

## What is there
- baker.mcp.connected.list lists every platform the company signed in to, each with its id, the login and whether a person must sign in again; and the apps and servers it connected.
- baker.credentials.list lists the keys the company saved, by name, with the websites each may go to. You only ever see names, never a value.

## When something is missing
Only the person can sign in or paste a key, and never in this conversation.
- One platform to connect for the work in hand: connect_platform. Where this app can open Baker's page for the person, the call waits for them there and carries on once they're connected; elsewhere it answers a link, and you call it again once they say they finished.
- baker.setupLinks.create (or create_setup_link) makes a link for exactly what is missing: connect for platforms ("google-ads", "meta", "linkedin", "hubspot", "google-analytics", …), credentials for a tool's key ([{ label, hosts, help, name }]), tags for ids a person has to look up. Whoever holds the accounts opens it, with no Baker login.
- Give the person the url, say in one line what they will be asked, and wait for them to say they finished. baker.setupLinks.list shows how far each link got, and is worth reading before making another.

## After they finish
Do the rest yourself, without asking again: read baker.mcp.connected.list or baker.credentials.list, then put the connection's id or the key's placeholder ({{credential:meta_capi}}) where it belongs (a tag, a Form's delivery, a send to a platform), prepare it and take it through the publish review.
