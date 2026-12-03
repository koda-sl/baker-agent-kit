# Working with the Baker agent kit

Use `skills/baker-events/SKILL.md` for Events API integration and `skills/baker-marketing-review/SKILL.md` for authenticated company work. Read the current contracts linked from each skill before using an API.

- Keep public documentation access separate from company access. The documentation MCP server and public test key cannot read company information or send live events.
- Complete company sign-in through the MCP client's OAuth flow. Never ask for credentials in chat or store them in this repository.
- Discover company tools through the live server. Respect the connected person's permissions and ask which company to use when the choice is unclear.
- Keep retry identifiers stable. Follow returned retry guidance instead of blindly repeating paid work.
- Link prepared work to its Baker review page. Publishing requires the person's action in Baker; do not describe preparation as a live change.
- Report what actually succeeded, including permission refusals and unsupported host features. Do not invent tools or capabilities.

The release workflow publishes these instructions as both `AGENTS.md` and `CLAUDE.md`.
