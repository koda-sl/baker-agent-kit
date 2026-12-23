# Baker agent kit

Connect an AI assistant to [Baker](https://withbaker.com) to review how a company's ads and landing pages are doing, prepare changes for the person to review and publish, or integrate conversion events. This repository is Baker's plugin for every assistant that installs plugins, plus the skills (guides) for the ones that only read skill files.

Everything here points at one Baker connection, `https://mcp.withbaker.com/mcp`. You sign in through the assistant's own sign-in, as yourself, and Baker applies your company roles. Nothing the assistant prepares goes live until you publish it. Remove the access at any time in Baker under Account, Connected apps.

## Install

| Assistant | How |
| --- | --- |
| Claude Code | `claude plugin marketplace add koda-sl/baker-agent-kit` then `claude plugin install baker@baker` |
| Claude (web, desktop, mobile) | [Add Baker as a custom connector](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Baker&connectorUrl=https%3A%2F%2Fmcp.withbaker.com%2Fmcp), or upload this repository as a ZIP under Customize, Plugins |
| ChatGPT | Plugins, **+**, Add custom MCP server: name `Baker`, URL `https://mcp.withbaker.com/mcp`, OAuth, then Create as a plugin |
| Codex | `codex plugin marketplace add koda-sl/baker-agent-kit` then `codex plugin add baker@baker`; or only the connection: `codex mcp add baker --url https://mcp.withbaker.com/mcp` and `codex mcp login baker` |
| Grok Build (formerly Cursor) | Open `cursor://anysphere.cursor-deeplink/mcp/install?name=baker&config=eyJ1cmwiOiJodHRwczovL21jcC53aXRoYmFrZXIuY29tL21jcCJ9`, or install this repository as a plugin (`.cursor-plugin/`) |
| Grok terminal | `grok mcp add --transport http baker https://mcp.withbaker.com/mcp` |
| VS Code and GitHub Copilot | Open `vscode:mcp/install?%7B%22name%22%3A%22baker%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.withbaker.com%2Fmcp%22%7D`, or add `koda-sl/baker-agent-kit` to `chat.plugins.marketplaces` |
| Antigravity | `agy plugin install https://github.com/koda-sl/baker-agent-kit` |
| Gemini CLI (Code Assist) | `gemini extensions install https://github.com/koda-sl/baker-agent-kit` |
| Perplexity | Computer, Plugins, Import plugin from GitHub: `koda-sl/baker-agent-kit`; or Connectors, add a custom remote connector with the URL above and OAuth |
| OpenClaw | `openclaw plugins install baker --marketplace koda-sl/baker-agent-kit`, then `openclaw mcp login baker` |
| Hermes Agent | `hermes skills install well-known:https://withbaker.com/.well-known/skills/working-with-baker`, and add the URL above under `mcp_servers` with `auth: oauth`, then `hermes mcp login baker` |
| Muse Code | `muse plugins install` with this repository, then `muse mcp login baker` |
| Manus | Connectors, Create, Add MCP by URL with the URL above; Settings, Skills, Import from GitHub with a folder under `skills/` |
| Any other skills-aware agent | `npx skills add koda-sl/baker-agent-kit` (the [skills CLI](https://skills.sh/docs/cli) sends anonymous discovery telemetry) |

Installing adds the guides and the connection; it does not sign you in or grant company access. The first time the assistant uses Baker, it opens Baker's sign-in. Never paste passwords, access tokens or keys into a chat.

## Connections

| Connection | URL | Access |
| --- | --- | --- |
| Baker | `https://mcp.withbaker.com/mcp` | Sign-in and explicit consent; a Baker account is required |
| Baker API documentation | `https://withbaker.com/docs/mcp` | Public documentation and event rehearsals; no account required |

Read permission allows company context; prepare permission allows authorized work for review. The documentation connection offers `search_docs`, `read_docs` and `test_events`; event rehearsals store nothing. Plugins for hosts that allow only one connection (ChatGPT, Codex, Agent Plugins) carry the Baker connection alone.

## Skills

| Skill | Use it to |
| --- | --- |
| `working-with-baker` | Start here: choose the company, find Baker's functions, prepare changes and publish them |
| `ad-changes` | Pause, resume, scale or edit campaigns, ad sets, ads and budgets |
| `tracking-tags` | Add, check or change pixels and analytics tags on landing pages |
| `connections` | Connect ad platforms and tools, or save a tool's key, on a Baker page |
| `events-and-leads` | Count conversions, send them to ad platforms, route Form leads |
| `routines-and-signals` | Choose a routine trigger, set up a webhook or receive MCP notifications |
| `performance-review` | Review how ads and landing pages are doing |
| `baker-marketing-review` | Overview of preparing marketing work for review |
| `baker-events` | Send server or CRM conversion events to Baker's Events API |

The first seven guides are also available through `baker_guide` on the default MCP connection.

## Plugin files

| File | Read by |
| --- | --- |
| `plugin.json`, `mcp.json` | [Agent Plugins](https://agent-plugins.org/) hosts, ChatGPT and Codex (OpenAI fields under `extensions`) |
| `.claude-plugin/`, `.mcp.json` | Claude Code, Claude plugin upload, Perplexity, OpenClaw, Muse Code |
| `.cursor-plugin/plugin.json` | Grok Build |
| `.antigravity-plugin/plugin.json`, `mcp_config.json` | Antigravity |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI |
| `.agents/plugins/marketplace.json` | Codex marketplaces |
| `skills/` | Every host above, Hermes, Manus and the skills CLI |

For programmatic company work, see the [task API guide](https://withbaker.com/tasks.md) and [A2A agent card](https://withbaker.com/.well-known/agent-card.json). Tasks can consume Baker credits.

## Support and security

- [Baker for assistants](https://withbaker.com/mcp)
- [Authentication and permissions](https://withbaker.com/auth.md)
- [Events API contract](https://withbaker.com/docs/openapi.json)
- [Developer documentation](https://withbaker.com/developers)
- [Privacy policy](https://withbaker.com/privacy) and [terms](https://withbaker.com/terms)
- Support: support@withbaker.com. Never include credentials or customer data in a public issue.

This repository is maintained by Baker's release workflow from its reviewed source. MIT licensed.
