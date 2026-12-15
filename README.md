# MarkLens: business records for AI assistants

https://marklens.ai

MarkLens holds the records that businesses and professionals publish about themselves: who they are, what they offer, their prices and their answers to common questions. This repo connects an AI assistant to those records through the MarkLens remote MCP server. It holds setup files only; the server itself runs at marklens.ai.

- Address: `https://marklens.ai/api/mcp` (Streamable HTTP)
- No sign-in and no API key
- Four tools, all read only

The set of published records is small and growing. When a business has not published one, the search says so.

## Tools

| Tool | What it returns |
|---|---|
| `find_business_record` | Up to 5 records matching a name or website, each with a `record_id` and a verification label |
| `get_verified_profile` | Role, location, summary, credentials, specialties and links, as published |
| `get_live_pricing` | Published prices, or a plain note that none are published |
| `get_verified_answers` | Published questions and answers |

Labels: **Domain verified** (email confirmed at the record's own domain), **Ownership confirmed by MarkLens** (checked by the team another way, with the method and date) and **Self-published** (identity not checked).

## Set up

**Claude (web and desktop):** MarkLens is listed in the Claude connector directory. Search for MarkLens under connectors and choose Connect.

**Claude Code, server only:**

```bash
claude mcp add --transport http marklens https://marklens.ai/api/mcp
```

**Claude Code, as a plugin:**

```bash
/plugin marketplace add ss1304/marklens-mcp
/plugin install marklens@marklens
```

**Cursor** (`.cursor/mcp.json`):

```json
{ "mcpServers": { "marklens": { "url": "https://marklens.ai/api/mcp" } } }
```

**Gemini CLI:**

```bash
gemini extensions install https://github.com/ss1304/marklens-mcp
```

## Try it

- "Find the MarkLens record for marklens.ai."
- "What prices does MarkLens publish on its record?"
- "What does the MarkLens record say about refunds?"

## Privacy

The server receives the name, website or question your assistant sends to a tool. MarkLens logs which tool was called, which assistant called it, how long it took and a one-way hash of the caller's IP address. It does not log the question text. Details: https://marklens.ai/privacy and https://marklens.ai/ai-connector

## Publish your own record

See what AI says about your business, free and without signup, at https://marklens.ai

Support: hello@marklens.ai. Operated by Purusartha Works Private Limited. MIT license (this repo only).
