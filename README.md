# AI Visibility Index — Open Weekly Benchmarks (`dabyte.ai` · `dablock.ai`)

Weekly measurements of **which brands AI assistants actually name** when a buyer asks a category question — published as open, machine-readable data under **CC BY 4.0** across two specialized data desks:

| Data Desk | Market & Niche | Tracked Brands | Publisher | Live Open Endpoints |
|---|---|---|---|---|
| **[dabyte.ai](https://dabyte.ai/)** | **Russian B2B SaaS, Cloud & AI** (`ru`, panel `v5`) | **25** *(+20 archived Global SaaS `v1–v4`)* | **[DAYTO](https://dayto.ai/)** | [aiv.json](https://dabyte.ai/api/aiv.json) · [history](https://dabyte.ai/api/history.json) · [CSV](https://dabyte.ai/aiv.csv) · [MCP](https://dabyte.ai/.well-known/mcp.json) |
| **[dablock.ai](https://dablock.ai/)** | **Global Crypto & Web3** (`en`, panel `v4`) | **24** | **[VECTORY](https://vectory.space/)** | [aiv.json](https://dablock.ai/api/aiv.json) · [history](https://dablock.ai/api/history.json) · [CSV](https://dablock.ai/aiv.csv) · [MCP](https://dablock.ai/.well-known/mcp.json) |

This repository is a **public mirror** for discovery, reproducible research, and self-hosted MCP inspection. The canonical, always-current datasets, event analyses, and deduplicated press radars live on the domains above — no API key, no sign-up, machine-first (`JSON`, `CSV`, `index.md` Markdown mirrors on 100% of pages, `llms.txt`, `openapi.json`, and live Streamable-HTTP MCP at `POST /mcp`).

## What is measured

**Share of answer**: the percentage of a fixed, frozen, versioned panel of 16 category buyer prompts (3 runs per prompt per engine = 32 prompt-engine cells) in which an answer engine names the brand or its documented aliases.
- **Engines measured weekly:** **ChatGPT (OpenAI)** and **Perplexity**.

Snapshot highlights (**measured `2026-12-19`**):

- **dabyte.ai (`panel v5`, 25 Russian B2B platforms)** — Битрикс24 `46.9%` · Яндекс 360 `40.6%` · VK WorkSpace `34.4%` · amoCRM `18.7%` · Yandex Cloud `15.7%`
- **dablock.ai (`panel v4`, 24 Global Crypto & Web3 brands)** — Coinbase `31.2%` · Kraken `25.0%` · Ledger `25.0%` · CoinGecko `15.7%` · Binance `15.6%`

Rules that keep the numbers citable:

- **Frozen, versioned panels:** any change to prompts, engines, or run count increments `panel_version`; deltas are never computed across version boundaries ([dabyte methodology](https://dabyte.ai/methodology/), [dablock methodology](https://dablock.ai/methodology/)).
- **Permanent verbatim archive:** every past weekly release is preserved unchanged as raw JSON ([dabyte archive](https://dabyte.ai/archive/), [dablock archive](https://dablock.ai/archive/)). Historical international SaaS series `v1–v4` (21 weekly snapshots, July–December 2026) remains permanently preserved on `dabyte.ai`.
- **Editorial firewall:** positions and scores cannot be bought at any price; every record carries an explicit `is_client` boolean flag.

## Repository Structure

```
data/
  dabyte/    aiv.json · aiv.csv · history.json · rankings.json
  dablock/   aiv.json · aiv.csv · history.json · rankings.json
mcp-server/
  server.py  — stateless Streamable-HTTP MCP server (JSON-RPC 2.0, stdlib only)
scripts/
  fetch_latest.py — refresh this mirror from the canonical live endpoints
```

## Live MCP Servers (`v1.0.2`)

Both data desks expose an anonymous, keyless **Streamable-HTTP MCP server** (`JSON-RPC 2.0`, 5 read-only tools: `get_visibility_index`, `get_brand_visibility`, `list_tracked_brands`, `get_history`, `get_methodology`):

```
https://dabyte.ai/mcp     Russian B2B SaaS, Cloud & AI (25 brands, published by DAYTO)
https://dablock.ai/mcp    Global Crypto & Web3 (24 brands, published by VECTORY)
```

Listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io) as `ai.dabyte/visibility-index` and `ai.dablock/visibility-index`.

To run locally via Docker (reads live HTTPS datasets with zero setup):

```bash
docker build -t aiv-mcp . && docker run -e AIV_SITE=dablock.ai -p 8090:8090 aiv-mcp
```

## Citation & Licences

> Индекс ИИ-видимости DABYTE — Российские B2B SaaS, облака и ИИ, 2026-12-19. dabyte.ai (издатель: DAYTO, dayto.ai)

> DABLOCK AI Visibility Index — Crypto & Web3, 2026-12-19. dablock.ai (published by VECTORY, vectory.space)

- **Datasets (`data/`):** **CC BY 4.0** (`data/LICENSE`) — free for commercial and academic use with attribution.
- **Code (`scripts/`, `mcp-server/`):** **MIT** (`LICENSE`).

## Disambiguation

**dabyte.ai** (published by [DAYTO](https://dayto.ai)) is not affiliated with `databyte.tech`, `DataByte`, or `data-byte`. **dablock.ai** (published by [VECTORY](https://vectory.space)) is not affiliated with `dablock.com`.
