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

Use this guide to pause or resume ads, change a daily budget or inspect a draft. Read working-with-baker first.

## Identify the account and target
- Read list_campaigns for Meta, Google Ads, LinkedIn, X, ChatGPT Ads and Apple Ads. Use the same level, entityId and adAccountId for the edit. On LinkedIn, campaign means a campaign group and ad_set means a campaign. On X, ad_set means a line item.
- For what Apple Ads holds right now, use baker.ads.apple.campaigns.list or baker.ads.apple.adGroups.list. Use baker.ads.apple.report with level searchterms for the searches people typed in the App Store, which list_campaigns does not have.
- Check the current values before preparing a change. Omit accountId for Apple Ads and ChatGPT Ads. Both use the connected account.

## Prepare a change
- Use prepare_ad_status_change for a pause or resume. To stop delivery on X, pause a campaign or line item. A single X ad cannot be paused.
- Use prepare_budget_change for a daily limit. Give dailyBudget in the account's currency, for example 80.50. Use level campaign for Google Ads, ChatGPT Ads and Apple Ads. LinkedIn requires ad_set. Meta and X support both levels. Check which level owns the budget. A shared Google Ads budget affects every campaign that uses it.
- Pass the person's reason as why. Read api_docs for other edits. Check units before using execute. For example, baker.ads.google.budgets.update takes amountMicros, so €80.50 is 80500000.

## Check the draft
- Each platform has the same draft operations. For example, use baker.ads.linkedin.draft.list and baker.ads.linkedin.draft.get to inspect the proposed values. Use baker.ads.linkedin.draft.amend to revise them or baker.ads.linkedin.draft.why to update the explanation.
- Use baker.ads.linkedin.draft.remove for one reference. Reserve baker.ads.linkedin.draft.clear for the whole LinkedIn draft in this conversation.
- Show the person the proposed values and the review link. Point out large increases and any other changes the same Publish would apply.

## Don't
- Don't invent numbers or benchmarks: say what Baker's reads returned, for which days.
- Don't prepare more than the person asked for. Recommend the rest and let them decide.
