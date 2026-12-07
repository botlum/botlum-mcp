# Installing the Botlum MCP server

Botlum is a hosted, remote MCP server. There is nothing to download, build or run: the client connects to an HTTPS endpoint.

- URL: `https://dash.botlum.com/mcp`
- Transport: streamable HTTP
- Auth: a Botlum API key sent as `Authorization: Bearer bl_...` (clients with MCP OAuth support can sign in in the browser instead)
- Access: read-only

## Steps

1. Ask the user for their Botlum API key. A workspace admin creates it in the Botlum app under **API and MCP** → **Create key**. It starts
   with `bl_` and is shown once. Without an account, the user can start a 7-day free trial at https://botlum.com/ (no card needed).
2. Add the server to the MCP settings file. For Cline (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "botlum": {
      "type": "streamableHttp",
      "url": "https://dash.botlum.com/mcp",
      "headers": {
        "Authorization": "Bearer bl_your_key"
      },
      "disabled": false
    }
  }
}
```

3. Check the connection by calling `list_projects`. It returns the brands the workspace tracks; every other workspace tool takes a project id
   from it.

## Tools

`list_projects`, `get_visibility_overview`, `get_visibility_trend`, `compare_brands`, `get_visibility_matrix`, `list_prompts`, `get_answer`,
`list_cited_sources`, `get_source_gap`, `list_discovered_brands`, `list_ai_rankings`, `get_ai_ranking`.

Descriptions: https://botlum.com/docs/api/mcp-tools/

## Errors

- 401: no key, or a revoked key.
- 404: not found in this key's workspace.
- 429: over 60 requests a minute; wait the seconds in `Retry-After`.
