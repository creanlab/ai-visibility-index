# MCP Server — AI Visibility Index (`v1.0.2`)

The Model Context Protocol server behind [dabyte.ai](https://dabyte.ai/) and [dablock.ai](https://dablock.ai/), exposing weekly measured brand share-of-answer benchmarks to any MCP client (Claude, ChatGPT, Cursor, VS Code, Windsurf, Cline).

**Live remote endpoints** (Streamable HTTP, JSON-RPC 2.0, anonymous, no API key):

```
https://dabyte.ai/mcp     Russian B2B SaaS, Cloud & AI — 25 brands (published by DAYTO, dayto.ai)
https://dablock.ai/mcp    Global Crypto & Web3 — 24 brands (published by VECTORY, vectory.space)
```

Listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io) as `ai.dabyte/visibility-index` and `ai.dablock/visibility-index` (`v1.0.2`).

## Tools (5 read-only tools)

| Tool | Returns |
|---|---|
| `get_visibility_index` | Full current release: every tracked brand, rank, overall & per-engine share of answer, commercial intent, quadrant |
| `get_brand_visibility` | Detailed card for one brand by `slug`: per-engine share, rank, quadrant, prompt hits |
| `list_tracked_brands` | Authoritative list of tracked brands and slugs for the active panel |
| `get_history` | Full weekly time series per brand with `panel_version` annotations |
| `get_methodology` | Frozen 16-prompt panel, engine weights, scoring rules, and editorial firewall |

## Quick Test

```bash
curl -X POST https://dabyte.ai/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

```bash
curl -X POST https://dablock.ai/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"get_brand_visibility","arguments":{"slug":"coinbase"}}}'
```

## Architecture & Licence

- `server.py` — single-file Python standard-library server (`ThreadingHTTPServer`), zero external dependencies, `readOnlyHint: true`, structured `outputSchema` on every tool.
- All dataset measurements are **CC BY 4.0**; server source code is **MIT**. Placement in the index cannot be bought.
