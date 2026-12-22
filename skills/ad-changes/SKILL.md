---
name: ad-changes
description: "Use when the person wants to pause, resume, scale or edit Meta, Google Ads, LinkedIn, X, ChatGPT Ads or Apple Ads campaigns, ad sets, ads or budgets."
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

# Changing ads

For Meta, Google Ads, LinkedIn, X, ChatGPT Ads and Apple Ads: pausing, resuming, budgets, and edits to campaigns, ad sets and ads. Read working-with-baker first.

## Look first
- How it is doing: ads.performance.overview (totals, by platform) and ads.performance.entities (by campaign, ad set or ad) for the days the person cares about. Quote the dates.
- What is there now, with the ids a change needs: ads.meta.campaigns, ads.meta.adsets, ads.meta.ads; ads.google.campaigns.list and ads.google.budgets.list; the same per platform (api_docs lists them).

## Change
- Pause and resume: prepare_ad_status_change, on any of the six platforms. Budgets: prepare_budget_change (Meta, Google Ads). Anything else through execute:
- Pause and resume from code: the platform's pause and resume functions (ads.meta.campaigns.pause, ads.google.campaigns.pause, …); on Apple Ads, the item's update with its status (PAUSED or ENABLED).
- Budgets: ads.google.budgets.update, or the campaign's or ad set's update on Meta. The signature in api_docs says the field and its unit (Google counts in micros: 1 EUR = 1,000,000).
- Where a change asks why, give the person's reason in a sentence.

## Check what is prepared
- ads.meta.draft.list and ads.google.draft.list show what this conversation prepared there; their draft.remove takes one back.
- The publish review lists the same changes in plain words.

## Don't
- Don't invent numbers or benchmarks: say what Baker's reads returned, for which days.
- Don't prepare more than the person asked for. Recommend the rest and let them decide.
