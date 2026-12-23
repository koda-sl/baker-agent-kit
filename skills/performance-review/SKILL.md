---
name: performance-review
description: "Use when the person asks how their ads or landing pages are doing, wants a weekly review, or asks what changed."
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

# Reviewing performance

How the person's ads and landing pages are doing, a weekly review, or what changed. Read working-with-baker first.

## Read
- For synced ads, use ads.performance.overview.get for totals, ads.performance.trend for daily results and ads.performance.entities.list for individual campaigns, ad sets or ads. Check ads.performance.anomalies.list, ads.performance.pacing and ads.performance.changes.list for unusual days, spend against budget and account edits. For Apple Ads use ads.apple.report.
- For landing pages and Forms, use analytics.overview, analytics.landings and analytics.submissions.list.

## Compare
- Compare a period with the one just before it, of the same length, and say both date ranges.
- The latest days may not be settled yet: matureThrough says the last settled day per platform. Say so when the period runs past it.

## Say
- Lead with what matters for the person's goal (baker_context's card has it), then the numbers that support it, then what you'd do.
- Only numbers Baker's reads returned: no invented figures or industry benchmarks.
- Recommend; prepare a change only when the person asks for it.

## Every week, on its own
- When the person wants the review to run by itself ("every Monday review Google Ads and send it to my Grok routine"), prepare a routine with create_routine: its prompt says what to read and what to report, and sendTo names where the results go (Slack channels and destinations), exactly as list_destinations lists them. It runs once the person publishes it.
- A destination (a Grok routine, Zapier, Make, n8n, Manus, a webhook, an email address) is added by the person in Baker, under Routines: never ask for its address or key here. With none listed, tell them where to add it.
