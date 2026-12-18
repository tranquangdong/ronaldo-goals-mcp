# Ronaldo Goals MCP server

Free, public, remote [MCP](https://modelcontextprotocol.io) server that gives AI assistants the **live, sourced career goal count of Cristiano Ronaldo** on his road to 1,000 goals, plus every individual goal, the next match and a comparison with Lionel Messi.

- **Server URL:** `https://ronaldogoalstotal.com/mcp`
- **Transport:** Streamable HTTP, stateless
- **Auth:** none
- **Cost:** free
- **Registry name:** `com.ronaldogoalstotal/ronaldo-goals`
- **Website:** https://ronaldogoalstotal.com · **Docs:** https://ronaldogoalstotal.com/mcp/

Every result includes `checked_at`, a canonical `source_url` on ronaldogoalstotal.com and an `attribution` line. Data is CC BY-SA 4.0: please credit **ronaldogoalstotal.com**.

## Tools

| Tool | What it returns |
|---|---|
| `get_goal_count` | Current total, goals left to 1,000, latest goal, next match, provider counts, last-checked time |
| `get_goal` | Full record of one goal by career number (date, team, opponent, competition, venue, score, sources) |
| `search_goals` | Goals filtered by club, season, competition, opponent, venue, year or goal type |
| `get_next_match` | Upcoming Al-Nassr fixtures with kick-off (UTC) and the chance of reaching 1,000 by each |
| `get_projection` | When the 1000th goal is likely (median and 80% range) |
| `get_milestone` | A milestone goal such as 1, 500, 900 or 1000 |
| `compare_with_messi` | Ronaldo vs Messi career totals, goals per year and the gap |
| `get_stats` | Breakdowns by team, competition, season, year, venue, opponent or age |

All tools accept an optional `lang` (`en`, `pt`, `es`, `ar`, `fr`, `id`, `tr`, `vi`) for labels and canonical links.

**Resources:** `methodology` (how goals are counted), `sources`, `dataset` (full CSV).

## Connect

### Claude (claude.ai / Claude Desktop)
Settings → Connectors → **Add custom connector** → URL `https://ronaldogoalstotal.com/mcp`

### Claude Code
```bash
claude mcp add --transport http ronaldo-goals https://ronaldogoalstotal.com/mcp
```

### ChatGPT
Settings → Apps & Connectors → Advanced → enable Developer mode → **Create** → MCP server URL `https://ronaldogoalstotal.com/mcp`, no authentication.

### Cursor (`~/.cursor/mcp.json`)
```json
{ "mcpServers": { "ronaldo-goals": { "url": "https://ronaldogoalstotal.com/mcp" } } }
```

### VS Code (`.vscode/mcp.json`)
```json
{ "servers": { "ronaldo-goals": { "type": "http", "url": "https://ronaldogoalstotal.com/mcp" } } }
```

### Any client (raw JSON-RPC)
```bash
curl -s https://ronaldogoalstotal.com/mcp \
  -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_goal_count","arguments":{}}}'
```

## Try asking

- "How many goals does Cristiano Ronaldo have right now?"
- "When is Ronaldo's next match and how many goals does he need for 1,000?"
- "List Ronaldo's goals against Barcelona."
- "Compare Ronaldo and Messi's career goals."

## Prefer plain HTTP?

The same data is available as a JSON API (no key): `https://ronaldogoalstotal.com/api/v1/summary.json` · [OpenAPI](https://ronaldogoalstotal.com/openapi.json) · [llms.txt](https://ronaldogoalstotal.com/llms.txt).

## How goals are counted

Official senior matches only; when sources disagree the competition organiser's match report wins, and every disagreement (e.g. goal #982, which Opta scores as an own goal) is flagged. Full rules: https://ronaldogoalstotal.com/methodology/

---

Independent fan project. Not affiliated with Cristiano Ronaldo, Al-Nassr, the Portuguese Football Federation or any club or league.
