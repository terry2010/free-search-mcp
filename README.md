# @free-search/mcp

[![npm](https://img.shields.io/npm/v/@free-search/mcp)](https://www.npmjs.com/package/@free-search/mcp)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![llms.txt](https://img.shields.io/badge/llms.txt-agent--readable-purple)](llms.txt)

Keyless web search MCP server — stdio tools for MCP hosts, no API keys, no accounts. Scoped-name alias of [free-mcp-search](https://www.npmjs.com/package/free-mcp-search): same engine chain, same tools, different package name for hosts that prefer scoped identifiers.

Part of the [free-search](https://github.com/terry2010/free-search) family.

## Works with every agent host

One MCP server, every harness. Dedicated zero-approval plugins exist for most hosts — or configure the MCP server directly anywhere:

| Host | Install |
|---|---|
| Claude Code | `claude plugin marketplace add terry2010/claude-free-search` |
| Cursor / Antigravity / Kilo / Mistral Vibe / Cline / JetBrains Junie / Warp | see the `terry2010/<host>-free-search` repos on GitHub |
| Copilot CLI | `copilot plugin install terry2010/copilot-free-search` |
| Codex | `~/.codex/config.toml` `[mcp_servers]` — command `npx`, args `["-y", "@free-search/mcp"]` |
| Any other MCP host | stdio: `npx -y @free-search/mcp` |

Zero keys, zero accounts, works with any model — including local and non-US models that hosted search tools abandon.

## Install

```bash
npm install -g @free-search/mcp
```

## Use

```bash
free-search-mcp      # starts the stdio MCP server (meant for MCP host configuration)
```

Point your MCP host at it:

```json
{ "mcpServers": { "free-search": { "command": "npx", "args": ["-y", "@free-search/mcp"] } } }
```

Tools exposed: `free_search` (search with fallback or fan-out), `free_fetch` (fetch a page as clean markdown) and `free_search_test` (live engine health probe).

CLI toggles: `free-search-mcp log on|off|status` — opt-in local JSONL evidence log at `~/.free-search/logs/` (off by default; never visible to the model).

## Why it exists

- **Zero API keys, zero accounts** — every engine in the chain is free and anonymous
- **Failure-aware fallback** — soft-blocked or rate-limited engines cool down automatically, the chain reorders itself
- **25 engines** — Bing, DuckDuckGo, Baidu-family, independent indexes and more
- **Consensus fan-out** — `engine: "all"` queries engines in parallel and ranks URLs seen by multiple engines higher

## Family

- [free-search](https://www.npmjs.com/package/free-search) — flagship CLI + MCP server
- [free-mcp-search](https://www.npmjs.com/package/free-mcp-search) — unscoped-name sibling of this package
- [free-search-core](https://www.npmjs.com/package/free-search-core) — the engine chain library everything here is built on
- [opencode-free-search](https://www.npmjs.com/package/opencode-free-search) — opencode plugin
- [pi-free-search](https://www.npmjs.com/package/pi-free-search) — pi coding agent extension

Sibling packages sharing the same engine chain: installing more than one is fine — overlapping command names resolve to the same implementation.

## License

MIT
