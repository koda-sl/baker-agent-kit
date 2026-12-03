# Baker agent kit

Connect an AI assistant to [Baker](https://withbaker.com) to read company marketing context, prepare work for review, or integrate conversion events.

## Install the skills

```sh
npx skills add koda-sl/baker-agent-kit
```

Choose `baker-events` for server or CRM event delivery, or `baker-marketing-review` for company marketing work. Installation adds instructions; it does not sign you in or grant company access. The [skills CLI documentation](https://skills.sh/docs/cli) explains installation and its anonymous discovery telemetry.

## Connect an assistant

Add a remote Streamable HTTP MCP server in your assistant's connection settings:

| Connection | URL | Access |
| --- | --- | --- |
| Baker | `https://mcp.withbaker.com/mcp` | OAuth sign-in and explicit consent; existing Baker account required |
| Baker API documentation | `https://withbaker.com/docs/mcp` | Public documentation and event rehearsals; no account required |

Use the assistant's OAuth sign-in flow for Baker. Never paste passwords, access tokens or Events sending keys into chat. Read permission allows company context; prepare permission allows authorized work for review. Company roles still apply. Remove access in Baker's connected-app settings when finished.

The documentation server offers `search_docs`, `read_docs` and `test_events`. Event rehearsals store nothing. Compatible MCP Apps hosts can display its interactive documentation and event tester; support depends on the host.

For programmatic company work, see the [task API guide](https://withbaker.com/tasks.md) and [A2A agent card](https://withbaker.com/.well-known/agent-card.json). Tasks can consume Baker credits. Follow returned review links: these interfaces do not publish work. Internal shared information can apply immediately where Baker explicitly says so.

## Plugin files

`plugin.json` and `mcp.json` follow the [Agent Plugins specification](https://agent-plugins.org/). Import them only in clients that support that format; other clients can use the connection URLs above. `AGENTS.md` and `CLAUDE.md` contain the same guidance for assistants working in this kit.

## Support and security

- [Authentication and permissions](https://withbaker.com/auth.md)
- [Events API contract](https://withbaker.com/docs/openapi.json)
- [Developer documentation](https://withbaker.com/developers)
- [Privacy policy](https://withbaker.com/privacy)
- Support: support@withbaker.com. Never include credentials or customer data in a public issue.

This repository contains public integration instructions and connection manifests. Baker's release workflow maintains these files from their reviewed source.
