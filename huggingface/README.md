---
license: cc-by-4.0
language:
- en
- ru
pretty_name: AI Visibility Index (dabyte.ai + dablock.ai)
tags:
- ai-visibility
- share-of-answer
- aeo
- geo
- llm
- chatgpt
- perplexity
- saas
- crypto
- web3
- benchmark
- time-series
size_categories:
- 1K<n<10K
---

# AI Visibility Index — Weekly Share-of-Answer Benchmarks (`dabyte.ai` + `dablock.ai`)

Weekly measurements of **which brands AI assistants actually name** when buyers ask category questions across a frozen, versioned 16-prompt panel (ChatGPT & Perplexity, 3 runs per prompt):

- **[dabyte.ai](https://dabyte.ai/)** — **Russian B2B SaaS, Cloud & AI** (`panel v5`, 25 Russian platforms + 21-week archived Global SaaS `v1–v4` series), published by **[DAYTO](https://dayto.ai/)**.
- **[dablock.ai](https://dablock.ai/)** — **Global Crypto & Web3** (`panel v4`, 24 global exchanges, wallets, DeFi protocols, L2s, and auditors, 20+ weekly snapshots), published by **[VECTORY](https://vectory.space/)**.

## Live Keyless Endpoints (CC BY 4.0)

- **DABYTE (RU B2B SaaS, Cloud & AI):** https://dabyte.ai/api/aiv.json · https://dabyte.ai/api/history.json · https://dabyte.ai/aiv.csv · MCP `POST https://dabyte.ai/mcp`
- **DABLOCK (Global Crypto & Web3):** https://dablock.ai/api/aiv.json · https://dablock.ai/api/history.json · https://dablock.ai/aiv.csv · MCP `POST https://dablock.ai/mcp`

Every historical weekly snapshot is archived verbatim at https://dabyte.ai/archive/ and https://dablock.ai/archive/. Placement in the index cannot be bought (`editorial firewall`); every record carries an `is_client` boolean flag.

## Schema (`aiv.json` → `entries[]`)

| Field | Description |
|---|---|
| `brand`, `domain` | Tracked brand name and canonical domain |
| `visibility_score` | Share of answer across measured engines (0–100%) |
| `per_engine` | Per-engine share of answer (`openai`, `perplexity`) |
| `rank` | Rank in the current weekly release (`1` = highest share of answer) |
| `delta` | Percentage-point change vs. previous release of the same `panel_version` |
| `commercial_intent` | Category buyer-intent weight (`0–100`) |
| `quadrant` | AI standing quadrant (`Leaders`, `Contenders`, `Narrow reach`, `Visibility gap`) |
| `panel_version` | Frozen prompt-panel version (`5` for DABYTE RU, `4` for DABLOCK Global) |
| `is_client` | Explicit disclosure flag (`false` = no commercial relationship) |

## Citation

> DABYTE AI Visibility Index — Russian B2B SaaS, Cloud & AI (dabyte.ai, published by DAYTO, dayto.ai)
> DABLOCK AI Visibility Index — Global Crypto & Web3 (dablock.ai, published by VECTORY, vectory.space)
