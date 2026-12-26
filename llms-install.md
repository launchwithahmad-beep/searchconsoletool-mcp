# Installing the Search Console Tool MCP server

Search Console Tool is a hosted remote server, so there is nothing to clone, build or run.

1. Add this to the MCP settings file:

```json
{
  "mcpServers": {
    "search-console-tool": { "type": "streamableHttp", "url": "https://searchconsoletool.com/api/mcp" }
  }
}
```

2. The user signs in on searchconsoletool.com when the app asks and presses Allow (OAuth; no API key needed).
3. Check the connection by calling `list_sites`.
