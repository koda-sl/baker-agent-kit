---
name: baker-marketing-review
description: Use when a person asks to review company marketing performance, research campaign context, or prepare Landings, Forms or marketing content for review in Baker.
---

# Prepare marketing work in Baker

Connect the person's MCP client to https://mcp.withbaker.com/mcp. Let the client complete OAuth sign-in; never ask for passwords or tokens in chat. See https://withbaker.com/auth.md.

1. Discover the live tools with tools/list. Call baker_context to select the company and read its context. If several companies match, ask which one the person means.
2. Use the live api_docs tool to find the supported operations. Do not infer operations from old examples or try the Events API key against this server.
3. Read only the information needed for the request. Respect the permissions returned for the connected person; a viewer cannot prepare changes.
4. Prepare authorized work through the available tools. Explain what was prepared and link the person to the review URL Baker returns.
5. The person reviews and publishes in Baker. Do not claim a draft is live, invent a publish tool, or bypass a refusal with another company's credentials.

Use the separate public documentation server at https://withbaker.com/docs/mcp for API integration questions; it has no access to company data.
