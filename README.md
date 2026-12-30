# JUNO COMMERCE AI video data — MCP server

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/fossil5945-cyber/juno-ai-video-mcp)

**Read-only remote MCP server from JUNO COMMERCE: public AI video festival deadlines (36 events), AI video model specifications (13 models), and recent AI videos on YouTube in order of view count.**

- **Endpoint:** `https://junocommerce.kr/mcp` — Streamable HTTP (POST JSON-RPC), no authentication, read-only
- **Registry name:** `kr.junocommerce/ai-video-data`
- **Publisher:** JUNO COMMERCE (https://junocommerce.kr/) — a Korean video production company that makes commercials, music videos, promotional films, animation, short-form videos and dramas with generative AI
- **Website:** https://junocommerce.kr/en/data/
- **Server card (live metadata):** https://junocommerce.kr/mcp/server-card
- **Documentation-only repository:** this repository contains no source code and no proprietary material. The server is hosted at the endpoint above.

## Tools

| Tool | What it returns | Filters |
| --- | --- | --- |
| `list_ai_festivals` | AI film festivals and AI video contests whose entry deadline has not passed: deadline, region (in or outside Korea), allowed length, entry fee, prize, subtitle rule and official URL, sorted by deadline | `deadline_from`, `deadline_to`, `region`, `free_only`, `length_sec`, `id`, `offset` |
| `list_ai_video_models` | AI video generation models compared by official specification: maximum clip length, resolutions, native audio, open weights and official API price | `developer`, `min_duration_sec`, `native_audio`, `open_weights`, `id`, `offset` |
| `list_ai_video_rankings` | AI-made videos (short films, music videos, ads, festival entries) published on YouTube in the last 7 or 30 days, in order of the view count YouTube reports; refreshed twice a day. It is not a chart of all of YouTube: only videos found with a fixed set of AI-video search terms and labelled as AI are listed. No score or growth figure is calculated. | `period`, `category`, `limit`, `offset` |
| `how_to_contact_juno` | How a person can ask JUNO COMMERCE to make a video (inquiry form, email, KakaoTalk channel). It does not send anything. | none |

All four tools are read-only and need no API key or sign-in.

In the festival and model data, every value was read from the organiser's or developer's own page on the date in `checked`; `null` means the official page did not state it. Rules and prices change, so confirm on the linked official page before submitting or buying.

Snapshot at 2026-12-30: **36** AI film festivals and contests, **13** AI video generation models. The live `count` in the tool's answer is authoritative.

The data of `list_ai_video_rankings` comes from YouTube (YouTube API Services). It is separate from the two datasets and is **not** under CC BY 4.0. When you show its results, name YouTube as the source and keep the link to each video. The same list as a page: https://junocommerce.kr/en/tools/ai-video-rankings/ · YouTube Terms of Service: https://www.youtube.com/t/terms

## Connect

### Claude (claude.ai, Claude Desktop) — custom connector

1. Open **Settings → Connectors → Add → Add custom connector**.
2. URL: `https://junocommerce.kr/mcp`
3. Sign-in method: **No sign-in** (the server requires no authentication).

### Claude Code (CLI)

```bash
claude mcp add --transport http ai-video-data https://junocommerce.kr/mcp
```

### Cursor — `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project)

```json
{
  "mcpServers": {
    "juno-ai-video-data": {
      "url": "https://junocommerce.kr/mcp"
    }
  }
}
```

### Codex — `~/.codex/config.toml` (CLI and IDE extension)

```toml
[mcp_servers.juno-ai-video-data]
url = "https://junocommerce.kr/mcp"
```

Or from the command line:

```bash
codex mcp add juno-ai-video-data --url https://junocommerce.kr/mcp
```

### Claude Desktop — `claude_desktop_config.json` (via the `mcp-remote` bridge)

Claude Desktop's JSON config file is for local stdio servers; for a remote server, use the custom connector above. If you prefer the config file, bridge the endpoint with `mcp-remote`:

```json
{
  "mcpServers": {
    "juno-ai-video-data": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://junocommerce.kr/mcp"]
    }
  }
}
```

## Public data — plain HTTPS files (no MCP client needed)

The festival and model data the server returns is also published as free, read-only files. Licensed CC BY 4.0 (see [License](#license)). The YouTube list is not part of these files.

- Data index: https://junocommerce.kr/data/
- AI film festivals and contests (JSON): https://junocommerce.kr/api/ai-festivals.json
- AI video generation models (JSON): https://junocommerce.kr/api/ai-models.json
- OpenAPI 3.1 description of the two JSON files: https://junocommerce.kr/openapi.json
- Entry deadlines as a calendar (iCalendar): https://junocommerce.kr/api/ai-festivals.ics
- News feed (RSS) — new contests, coming deadlines, changed values, new models: https://junocommerce.kr/feed.xml
- Agent card (A2A AgentCard, discovery only — no A2A task endpoint): https://junocommerce.kr/.well-known/agent-card.json
- Addresses for AI agents: https://junocommerce.kr/agents.txt
- llms.txt: https://junocommerce.kr/llms.txt

## Registry and directory listings

- **Official MCP Registry** — `kr.junocommerce/ai-video-data`:
  https://registry.modelcontextprotocol.io/v0/servers/kr.junocommerce%2Fai-video-data/versions/latest
- **Glama** — https://glama.ai/mcp/connectors/kr.junocommerce/ai-video-data
  (status Healthy, uptime 100% over the last 24 hours, TDQS A 4.3/5.0 — checked 2026-12-25)
- **mcptry** — https://mcptry.com/servers/kr.junocommerce/ai-video-data
  (verified publisher, 96/100 — checked 2026-12-26)

## Server metadata

- `server.json` in this repository follows the Official MCP Registry server schema
  (https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json), using the
  live endpoint's published values (version 1.3.0, as reported by `initialize` and
  https://junocommerce.kr/mcp/server-card).
- The Official MCP Registry entry currently lists version 1.1.0 (published 2026-12-25).

## License

The two public datasets — **Open AI film festivals and AI video contests** and
**AI video generation models: official specifications** — are licensed under the
Creative Commons Attribution 4.0 International License (CC BY 4.0):
https://creativecommons.org/licenses/by/4.0/

When you use them, credit **JUNO COMMERCE** together with the URL of the dataset:

- JUNO COMMERCE, "Open AI film festivals and AI video contests", https://junocommerce.kr/data/ai-festivals/
- JUNO COMMERCE, "AI video generation models: official specifications", https://junocommerce.kr/data/ai-models/

The licence covers those two datasets only — not the results of `list_ai_video_rankings` (their source
is YouTube), and not the videos, board posts or other pages of https://junocommerce.kr/. A `license` inside a model item is that model's own licence for its
weights, not the licence of the dataset.

The documentation and metadata in this repository are provided under the same CC BY 4.0
licence. This repository contains documentation only (no source code).

## Contact

- Inquiry form: https://junocommerce.kr/#contact (English: https://junocommerce.kr/en/#contact)
- Email: fossil5945@gmail.com
- KakaoTalk channel (JUNO Commerce): https://pf.kakao.com/_xowEkX
