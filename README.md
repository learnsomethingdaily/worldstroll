# World Stroll MCP server

Country guides and geography games: country of the day, flags, maps and facts.

World Stroll (https://worldstroll.com) is free to use. This is its public, read only [Model Context Protocol](https://modelcontextprotocol.io) server. No account, no API key and no sign-in.

**Server URL:** `https://worldstroll.com/mcp` (Streamable HTTP)

## Tools

- `country_guide`: Short guide to a country: food, history, fun facts, phrases
- `geography_games`: Today's geography puzzles and printables for groups

Every answer is a short summary with a link to the full page on World Stroll.

## Add it to your AI assistant

- **Claude** (claude.ai, Desktop): Settings, Connectors, Add custom connector, paste `https://worldstroll.com/mcp`.
- **Claude Code:** `claude mcp add --transport http worldstroll https://worldstroll.com/mcp`
- **ChatGPT:** Settings, Apps and Connectors, Advanced, Developer mode, then Create, paste `https://worldstroll.com/mcp` (no authentication).
- **Gemini CLI:** `gemini extensions install https://github.com/learnsomethingdaily/worldstroll`
- **Cursor:** add to `~/.cursor/mcp.json`:
  ```json
  { "mcpServers": { "worldstroll": { "url": "https://worldstroll.com/mcp" } } }
  ```
- **VS Code (GitHub Copilot):** add to `.vscode/mcp.json`:
  ```json
  { "servers": { "worldstroll": { "type": "http", "url": "https://worldstroll.com/mcp" } } }
  ```
- **Any other MCP client:** use `https://worldstroll.com/mcp` as a Streamable HTTP server.

Also listed in the official MCP Registry as `com.worldstroll/worldstroll`.

## Privacy

The server is read only and keeps no conversation data. See https://worldstroll.com/privacy.

## Support

https://worldstroll.com/contact
