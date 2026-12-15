# Install MarkLens

Remote MCP server, Streamable HTTP, no authentication, no environment variables.

Add to the client's MCP settings:

```json
{ "mcpServers": { "marklens": { "type": "http", "url": "https://marklens.ai/api/mcp" } } }
```

Cursor uses the same entry without `type`. Gemini CLI uses `httpUrl` in place of `url`.

Check it works: list the tools. There are four: `find_business_record`, `get_verified_profile`, `get_live_pricing`, `get_verified_answers`. Then call `find_business_record` with `{"query":"marklens.ai"}`; it returns one record.
