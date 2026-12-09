# MCP Server Token Benchmarks (Real `initialize` + `tools/list` Measurements)

> **Direct answer:** Every enabled MCP server injects its full JSON Schema (`tools/list`) into the LLM system prompt on **every single turn**. Across **31 popular MCP servers** probed via real JSON-RPC handshakes (`o200k_base` tokenizer), a single server consumes anywhere from **32 tokens** (`server-postgres`) to **70,300 tokens** (`getsentry/sentry-mcp`)—a **2,196× spread**. A typical 4-server coding stack (`github + playwright + firecrawl + context7`) injects **87 tools and 41,279 tokens per turn**, consuming **20.6% of a 200K context window** before the user types a single prompt.

**Live interactive tools & daily updated probe lab (100% free, browser-local):**
- **Live Benchmark Lab (updated daily):** https://ai.dengwolai.com/en/lab/
- **Paste-Your-Config MCP Token Calculator (JSON & Codex TOML):** https://ai.dengwolai.com/en/token/
- **Cursor / Claude JSON ↔ OpenAI Codex `config.toml` Converter:** https://ai.dengwolai.com/en/convert/
- **Curated Codex & Claude Code MCP Lists:** https://ai.dengwolai.com/en/for/codex/ | https://ai.dengwolai.com/en/for/claude-code/

---

## Key Findings (31 Servers Probed, Dec 2026)

1. **Tool count is a misleading proxy for context cost.** Average schema overhead is **372 tokens/tool**, but per-tool cost varies **33.6×**—from **32 tokens/tool** (`server-postgres`) and **77 tokens/tool** (`server-puppeteer`) up to **1,003 tokens/tool** (`server-sequential-thinking`, 1 deeply nested schema) and **1,076 tokens/tool** (`apify/apify-mcp-server`).
2. **One heavy server can blow your entire context budget.** Enabling `getsentry/sentry-mcp` alone adds **79 tools / 288.6 KB JSON Schema / 70,300 tokens**—**35.1% of a 200K context window** re-sent on every turn (over 1M input tokens in a 15-turn coding session).
3. **README tool counts frequently drift from reality.** For example, `microsoft/playwright-mcp` lists 21 tools in its README while real `tools/list` returns **25 tools (4.6k tokens)**; `modelcontextprotocol/servers` lists 7 while real handshake exposes **14 tools (2.9k tokens)**.
4. **Playwright vs. Chrome DevTools MCP cost trade-off.** `microsoft/playwright-mcp` exposes **25 tools / 4.6k tokens**, whereas `ChromeDevTools/chrome-devtools-mcp` exposes **33 tools / 7.3k tokens** (+2.7k tokens/turn). Full breakdown: https://ai.dengwolai.com/en/vs/playwright-mcp-vs-chrome-devtools-mcp/

---

## Full Benchmark Table (Sorted by Resident Context Tokens)

Methodology: Each MCP server is launched in an isolated environment, sent a real MCP JSON-RPC `initialize` → `notifications/initialized` → `tools/list` handshake, and the raw `tools` payload is measured in bytes and tokenized with `o200k_base`.

| # | Repository | Status | Real Tools | Schema Bytes | Measured Tokens | Tokens / Tool | Cold Start (incl. download) |
|---|---|---|---:|---:|---:|---:|---:|
| 1 | `getsentry/sentry-mcp` | ok | 79 | 288.6k | **70.3k** | 889 | 756ms |
| 2 | `firecrawl/firecrawl-mcp-server` | ok | 34 | 141.7k | **31.9k** | 939 | 476ms |
| 3 | `mongodb-js/mongodb-mcp-server` | ok | 31 | 85.0k | **19.3k** | 624 | 1029ms |
| 4 | `makenotion/notion-mcp-server` | ok | 24 | 76.2k | **17.5k** | 729 | 423ms |
| 5 | `haris-musa/excel-mcp-server` | ok | 46 | 69.1k | **17.1k** | 371 | 1051ms |
| 6 | `apify/apify-mcp-server` | ok | 13 | 61.5k | **14.0k** | 1076 | 1469ms |
| 7 | `supabase-community/supabase-mcp` | ok | 37 | 35.5k | **8.6k** | 231 | 521ms |
| 8 | `ChromeDevTools/chrome-devtools-mcp` | ok | 33 | 33.2k | **7.3k** | 223 | 369ms |
| 9 | `chrisryugj/korean-law-mcp` | ok | 10 | 21.4k | **6.1k** | 607 | 4469ms |
| 10 | `DeusData/codebase-memory-mcp` | ok | 17 | 21.7k | **5.0k** | 296 | 547ms |
| 11 | `microsoft/playwright-mcp` | ok | 25 | 21.2k | **4.6k** | 184 | 421ms |
| 12 | `zhouxiaoka/autoclip` | ok | 20 | 18.1k | **4.4k** | 221 | 2589ms |
| 13 | `modelcontextprotocol/server-github` | ok | 26 | 15.9k | **3.5k** | 136 | 290ms |
| 14 | `modelcontextprotocol/servers` | ok | 14 | 13.1k | **2.9k** | 206 | 330ms |
| 15 | `modelcontextprotocol/server-memory` | ok | 9 | 11.1k | **2.4k** | 272 | 326ms |
| 16 | `modelcontextprotocol/server-git` | ok | 14 | 9.6k | **2.2k** | 158 | 460ms |
| 17 | `MarkusPfundstein/mcp-obsidian` | ok | 15 | 9.1k | **2.1k** | 137 | 384ms |
| 18 | `modelcontextprotocol/server-everything` | ok | 13 | 7.7k | **1.7k** | 131 | 537ms |
| 19 | `tavily-ai/tavily-mcp` | ok | 5 | 7.7k | **1.7k** | 331 | 424ms |
| 20 | `bethington/ghidra-mcp` | ok | 8 | 6.4k | **1.5k** | 189 | 271ms |
| 21 | `exa-labs/exa-mcp-server` | ok | 3 | 6.6k | **1.5k** | 500 | 382ms |
| 22 | `upstash/context7` | ok | 2 | 5.6k | **1.2k** | 614 | 452ms |
| 23 | `modelcontextprotocol/servers-time` | ok | 3 | 4.3k | **1.1k** | 351 | 438ms |
| 24 | `modelcontextprotocol/server-sequential-thinking` | ok | 1 | 4.6k | **1.0k** | 1003 | 317ms |
| 25 | `slack/mcp-server` | ok | 8 | 3.1k | **681** | 85 | 360ms |
| 26 | `modelcontextprotocol/server-puppeteer` | ok | 7 | 2.4k | **540** | 77 | 660ms |
| 27 | `modelcontextprotocol/server-sqlite` | ok | 5 | 1.6k | **365** | 73 | 302ms |
| 28 | `modelcontextprotocol/server-fetch` | ok | 1 | 1.4k | **326** | 326 | 431ms |
| 29 | `modelcontextprotocol/server-brave-search` | ok | 2 | 1.5k | **319** | 160 | 407ms |
| 30 | `modelcontextprotocol/server-postgres` | ok | 1 | 131 | **32** | 32 | 659ms |
| 31 | `bytebase/dbhub` | failed | — | — | — | — | 7553ms |

*Want to check your own stack? Paste your `mcp.json` or Codex `config.toml` into the browser-local calculator (no upload): https://ai.dengwolai.com/en/token/*

---

## Cursor / Claude `mcp.json` → OpenAI Codex `config.toml` Cheat Sheet

Cursor, Claude Desktop, Claude Code, and Windsurf use JSON (`mcpServers`), whereas **OpenAI Codex CLI** reads `~/.codex/config.toml` under `[mcp_servers.<name>]`.

| Field | Cursor / Claude JSON | OpenAI Codex TOML |
|---|---|---|
| Top-level block | `"mcpServers": { "playwright": { ... } }` | `[mcp_servers.playwright]` |
| Command & args | `"command": "npx", "args": ["-y", "@playwright/mcp"]` | `command = "npx"` / `args = ["-y", "@playwright/mcp"]` |
| Env variables | `"env": { "API_KEY": "..." }` | `[mcp_servers.playwright.env]` + `API_KEY = "..."` |

Convert entire configs bidirectionally (with field normalization for `http_headers` / `serverUrl` / `httpUrl`) locally in your browser:
👉 **https://ai.dengwolai.com/en/convert/**

---

## How to Keep Your Context Window Healthy

1. **Stay under 10% static overhead (~20,000 tokens on a 200K window).** Above ~30–50 active tools, both API cost and tool-selection accuracy degrade noticeably.
2. **Scope heavy servers per-project.** Keep `sentry-mcp` (70.3k), `firecrawl` (31.9k), or `mongodb` (19.3k) in project-local `.mcp.json` instead of global user config.
3. **Prefer lightweight alternatives when possible.** `server-puppeteer` (540 tokens) vs `playwright-mcp` (4.6k) vs `chrome-devtools-mcp` (7.3k) gives you a 13× range depending on what you actually need.

---

## Related Free Local Developer Tools

- **AI Open-Source Radar (Verified MCPs + Config Tools):** https://ai.dengwolai.com/en/
- **DengWoLai (68 Free Browser-Local Utilities — PDF, Images, JSON/YAML, Zero Upload):** https://dengwolai.com/en/

## License

MIT — benchmark table & methodology open for citation with attribution.
