<p align="center">
  <a href="https://botlum.com/"><img src="assets/logo.png" alt="Botlum" width="96" height="96"></a>
</p>

<h1 align="center">Botlum MCP server</h1>

<p align="center">
  Ask your AI assistant which brands ChatGPT, Gemini, Google AI Mode and other AI engines recommend,<br>
  with the answers, the sources they cite and your competitors.
</p>

<p align="center">
  <a href="https://botlum.com/">Website</a> ·
  <a href="https://botlum.com/docs/api/connect-assistant/">Docs</a> ·
  <a href="https://botlum.com/docs/api/mcp-tools/">Tools</a> ·
  <a href="https://botlum.com/ai-rankings/">Free AI visibility rankings</a> ·
  <a href="https://botlum.com/#pricing">Pricing</a>
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/com.botlum/botlum"><img src="https://glama.ai/mcp/connectors/com.botlum/botlum/badges/score.svg" alt="Botlum MCP connector on Glama"></a>
</p>

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-botlum-botlum-mcp-c3ffe62e/badge.svg)](https://www.tensorblock.co/mcp/servers/github-botlum-botlum-mcp-c3ffe62e)

---

[Botlum](https://botlum.com/) is an AI visibility tracker (GEO / AEO). It asks AI engines the questions your customers ask, every day, and
records which brands each answer names, how, and which pages it cites. This MCP server gives your assistant read access to that data, so you
can ask in plain words:

- "How visible were we in AI answers last month, and did it go up?"
- "Which competitor does ChatGPT recommend more than us, and for which questions?"
- "Which sites do the answers cite for our competitors but never for us?"
- "Show me what Gemini answered to 'best CRM for small business' yesterday."
- "Which brands do the answers name that we don't track yet?"
- "Who are the top brands in Botlum's AI visibility ranking for CRM software?"

This repository holds the server's description and connection instructions. The server itself is hosted by Botlum; there is nothing to
install or run.

## Endpoint

```
https://dash.botlum.com/mcp
```

Remote MCP over streamable HTTP. Sign-in is **OAuth** (the client opens a Botlum page in your browser, you pick the workspace and allow read
access) or an **API key** sent as `Authorization: Bearer bl_...`. Access is read-only.

The server is listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/) as `com.botlum/botlum`
([`server.json`](server.json)).

## Connect

### claude.ai and Claude Desktop

Settings → **Connectors** → **Add custom connector**, name it "Botlum", paste `https://dash.botlum.com/mcp`, click **Connect**, sign in and
click **Allow**.

### ChatGPT

Settings → **Apps & Connectors** → create a connector (custom connectors may need developer mode, under the advanced settings), paste the URL
and choose OAuth.

### Claude Code

```bash
claude mcp add --transport http botlum https://dash.botlum.com/mcp
```

Then run `/mcp`, choose **botlum** and authenticate. With a key instead:

```bash
claude mcp add --transport http botlum https://dash.botlum.com/mcp --header "Authorization: Bearer bl_your_key"
```

### Codex

```bash
codex mcp add botlum --url https://dash.botlum.com/mcp
codex mcp login botlum
```

### Cursor

`.cursor/mcp.json` in a project, or `~/.cursor/mcp.json` for all projects:

```json
{
  "mcpServers": {
    "botlum": {
      "url": "https://dash.botlum.com/mcp",
      "headers": { "Authorization": "Bearer bl_your_key" }
    }
  }
}
```

### Other MCP clients

Any client that speaks MCP over streamable HTTP works: use the URL above and either OAuth or the `Authorization` header. A key is created
by a workspace admin in the app, under **API and MCP** → **Create key** ([API keys](https://botlum.com/docs/api/keys/)).

### One URL per workspace

To pin a workspace, put its name from the app's address before `/mcp`: `https://dash.botlum.com/your-workspace/mcp`. Agencies can add one
connector per client workspace; each reads only its own client.

## Tools

| Tool | What it returns |
|---|---|
| `list_projects` | The brands the workspace tracks, with their domains, other names and competitors. Start here. |
| `get_visibility_overview` | How often AI answers name the brand and each competitor over a range: visibility, citation rate, share of voice, sentiment, change against the previous range. |
| `get_visibility_trend` | One point per day and engine for the brand or a competitor. |
| `compare_brands` | The brand and each competitor side by side, overall and per engine. |
| `get_visibility_matrix` | Rows by prompt, country or topic, one cell per engine: where the brand wins or loses. |
| `list_prompts` | The questions tracked for a project, with country, language, topic and tags. |
| `get_answer` | One engine's answer to one prompt on one day: the text, cited sources, the searches it ran and the brands it named. |
| `list_cited_sources` | The domains and pages the answers cite, how often and for which brands. |
| `get_source_gap` | Domains cited in answers that name competitors but not the brand: the sites to get mentioned on. |
| `list_discovered_brands` | Brands the answers name that the project does not track yet. |
| `list_ai_rankings` | Botlum's public [AI visibility rankings](https://botlum.com/ai-rankings/): the categories per market. |
| `get_ai_ranking` | One ranking as its page shows it, for example [the best CRM software](https://botlum.com/ai-rankings/sales/best-crm-software/). |

Full descriptions and parameters: [MCP tools](https://botlum.com/docs/api/mcp-tools/). The same data is in the
[REST API](https://botlum.com/docs/api/reference/); for scripts and reports in Python see
[botlum/botlum-api-examples](https://github.com/botlum/botlum-api-examples).

## Engines

ChatGPT, Gemini, Google AI Overviews and Google AI Mode on every plan. Add-on engines: Bing AI Mode, Bing AI Overview, Meta AI, Perplexity
(API), DeepSeek (API), Claude (API) and ChatGPT (API). See [engines](https://botlum.com/docs/engines/) and
[add-on engines](https://botlum.com/docs/addon-engines/).

## Account and price

The server reads a Botlum workspace, so you need an account. Every plan starts with a 7-day free trial without a card; plans start at $19 a
month. See [pricing](https://botlum.com/#pricing).

Free without an account:

- [Free AI visibility rankings](https://botlum.com/ai-rankings/): which brands nine AI engines name in 150 software categories, in six markets.
- [Free AI visibility check](https://botlum.com/check/): how AI answers one question about your market today.

## Learn more

- [Getting started](https://botlum.com/docs/getting-started/) · [How visibility is measured](https://botlum.com/docs/visibility/) · [Answers and sources](https://botlum.com/docs/answers-and-sources/)
- Botlum for [SaaS](https://botlum.com/for/saas/), [e-commerce](https://botlum.com/for/ecommerce/), [B2B](https://botlum.com/for/b2b/), [local business](https://botlum.com/for/local-business/) and [agencies](https://botlum.com/for/agencies/)
- Glossary: [AI visibility](https://botlum.com/docs/glossary/ai-visibility/), [GEO](https://botlum.com/docs/glossary/geo/), [AEO](https://botlum.com/docs/glossary/aeo/), [share of voice](https://botlum.com/docs/glossary/share-of-voice/)
- [Python examples for the API](https://github.com/botlum/botlum-api-examples): CSV and pandas exports, competitors, source gaps, a weekly Slack report
- [Tutorials](https://botlum.com/tutorials/) · [Compare Botlum](https://botlum.com/compare/) · [FAQ](https://botlum.com/docs/faq/)

## Support

support@botlum.com · [X](https://x.com/botlum_com) · [YouTube](https://www.youtube.com/@botlum_com) · [Bluesky](https://bsky.app/profile/botlum.com)

The contents of this repository are under the [MIT License](LICENSE). The Botlum service has its own [terms](https://botlum.com/terms/)
and [privacy policy](https://botlum.com/privacy/).
