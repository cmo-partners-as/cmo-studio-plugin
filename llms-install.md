# Installing the CMO Studio MCP server (for AI agents such as Cline)

CMO Studio is a remote MCP server. There is nothing to clone, build or run locally.

1. Add this server to the MCP settings (Cline: `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "cmo-studio": {
      "type": "streamableHttp",
      "url": "https://studio.cmopartners.co/mcp"
    }
  }
}
```

2. Connect. The server answers with the standard MCP OAuth sign-in: the person opens the link, signs in to CMO Studio (a free account is created on the way, no card) and picks which projects and rights the agent gets.

3. If the client cannot do OAuth, the person creates an access token in CMO Studio (https://studio.cmopartners.co, Administration -> Access tokens) and adds it as a header:

```json
"headers": { "Authorization": "Bearer <token>" }
```

Never ask the person to paste the token into the chat: they put it into the settings file themselves.

4. Check: call `list_projects`, then `studio_guide` for anything about CMO Studio. Plain-text facts and prices: https://studio.cmopartners.co/llms.txt and https://studio.cmopartners.co/pricing.md
