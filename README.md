# @free-search/mcp

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-terry2010-free-search-mcp-c5436f29/badge.svg)](https://www.tensorblock.co/mcp/servers/github-terry2010-free-search-mcp-c5436f29)

[![npm](https://img.shields.io/npm/v/@free-search/mcp)](https://www.npmjs.com/package/@free-search/mcp)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/keyless%20engines-25-blue)](https://github.com/terry2010/free-search-core)
[![llms.txt](https://img.shields.io/badge/llms.txt-agent--readable-purple)](llms.txt)
[![glama](https://glama.ai/mcp/servers/terry2010/free-search-mcp/badges/score.svg)](https://glama.ai/mcp/servers/terry2010/free-search-mcp)


Keyless web search MCP server — stdio tools for MCP hosts, 25 free engines, no API keys, no accounts. **Canonical MCP shell of the free-search family** — all family plugins and host configs reference this package. `free_*` tool names, scoped package name.

Siblings: [free-mcp-search](https://www.npmjs.com/package/free-mcp-search) (unscoped alias, same tools) and [@websearch/mcp](https://www.npmjs.com/package/@websearch/mcp) (`web_*` name series) — same engine chain, released in lockstep.

Part of the [free-search](https://github.com/terry2010/free-search) family.

## Works with every agent host

One MCP server, every harness. Dedicated zero-approval plugins exist for most hosts — or configure the MCP server directly anywhere:

| Host | Install |
|---|---|
| Claude Code | `claude plugin marketplace add terry2010/claude-free-search` |
| Codex / Grok | same marketplace — `terry2010/claude-free-search` serves all three |
| Copilot CLI | `copilot plugin install terry2010/copilot-free-search` |
| Cursor / Kilo / Junie / Cline / Vibe | see the `terry2010/<host>-free-search` repos on GitHub |
| opencode / pi | `opencode-free-search` / `pi-free-search` on npm |
| Any other MCP host | stdio config below |

Zero keys, zero accounts, works with any model — including local and non-US models that hosted search tools abandon.

*(The `antigravity-free-search` and `warp-free-search` repos exist but are frozen — zero-investment side products. Note: the dedicated plugin repos above wrap this canonical package — it is also the direct-config path for any MCP host.)*

## Install

```bash
npm install -g @free-search/mcp
```

Global install is optional — MCP hosts can also run it straight from the registry with `npx -y @free-search/mcp`, no install step. (The unscoped `free-search-mcp` name does not exist on npm — the scoped name is required.)

> **Bin name note:** this package's executable is `free-search-mcp` — unique across the family, no collision. (The `free-mcp-search` sibling ships a `free-search` bin that collides with the flagship CLI package's bin of the same name — see that package's README for details.)

## Use

Point your MCP host at it:

```json
{ "mcpServers": { "free-search": { "command": "npx", "args": ["-y", "@free-search/mcp"] } } }
```

Tools exposed: `free_search` (search with fallback or fan-out), `free_fetch` (fetch a page as clean markdown) and `free_search_test` (live engine health probe). Tool names are env-overridable via `FS_TOOL_SEARCH`/`FS_TOOL_FETCH`/`FS_TOOL_PROBE` — hosts can serve bare `search`/`fetch`/`probe` names for small models.

Debug logging (off by default, local JSONL only, never visible to the model):

```bash
free-search-mcp log on|off|status
```

## User configuration — `~/.free-search/config.json`

Optional control file, no env vars needed — loaded once at server start (restart the host to apply):

```json
{
  "chain": ["bing", "ddg", "exa"],
  "disabledEngines": ["tavily"],
  "searxngUrl": "https://your-instance.example.org",
  "keys": { "zhipu": "sk-..." },
  "blockedDomains": ["pinterest.com"],
  "maxResults": 10,
  "debugLog": false
}
```

Every key is optional. `chain` reorders the fallback order, `disabledEngines` removes engines entirely, `keys` configures keyed opt-in engines (wins over env vars), `timeRange` sets a default freshness filter (`{"days": 7}` or `"24h"`/`"3d"`/`"1w"`). Invalid entries are dropped — a broken file never takes the server down. The `FS_CONFIG` env var overrides the file path.

## Why it exists

- **Zero API keys, zero accounts** — every engine in the chain is free and anonymous
- **Failure-aware fallback** — soft-blocked or rate-limited engines cool down automatically, the chain reorders itself
- **25 engines** — Bing, DuckDuckGo, Baidu-family, independent indexes and more
- **Consensus fan-out** — `engine: "all"` queries engines in parallel and ranks URLs seen by multiple engines higher
- **Proxy-aware** — engine traffic honors `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY` including lowercase variants; required in CN-style networks, zero extra configuration

## Example — what `free_search` returns

Consensus fan-out (`engine: "all"`) output:

```
Fan-out: 32 unique results
1. Some result title [bing,duckduckgo] https://example.com/page
2. Another title [bing] https://example.org/other
...
bing: 14 ok
duckduckgo: 11 ok
brave: failed
```

URLs returned by multiple engines rank first; the trailer reports per-engine health.

## FAQ

**Does it need an API key or account?**
No. All 25 engines are keyless — no signup, no credit card, nothing to rotate. Optional engine keys only widen coverage.

**`@free-search/mcp` vs `free-mcp-search` vs `free-search` — which package do I want?**
`@free-search/mcp` (this one) is the **canonical MCP shell** — all family plugins reference it; pick it for new MCP host configs. `free-mcp-search` is the unscoped alias with identical `free_*` tools (use it only if a config already points there). `free-search` is the flagship CLI that *also* serves MCP via `--mcp`. For a terminal CLI use `npm i -g free-search`.

**How is this different from the search built into my AI host?**
Built-in search is usually a single backend that rate-limits or region-blocks silently. This server chains 25 engines with failure-aware fallback and adds consensus fan-out that ranks URLs several independent engines agree on.

**Does it work behind a corporate proxy or in restricted networks?**
Yes — engine traffic honors `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY` including lowercase variants. No extra configuration needed.

**What is it bad at?**
Breaking news (consensus fan-out structurally favors established pages) and guaranteed-volume workloads (keyless engines rate-limit; paid APIs win on hard queries).

## Family

One engine layer, many ways to use it — pick yours:

**This repo** — `@free-search/mcp` on npm: **the canonical MCP shell** — every family plugin's MCP config points here.

**More npm packages** (all keyless, all MIT):

- **MCP servers** — `free-mcp-search` (unscoped alias — same `free_*` tools), `@websearch/mcp` (sibling with `web_*` names); `free-search` flagship also serves MCP via `--mcp`
- **Terminal CLIs** — `free-search`, `free-search-cli`, `free-web-search`, `@websearch/cli` (bin `websearch`)
- **Native plugins** — `kilo-free-search` (Kilo), `opencode-free-search` (opencode editor), `pi-free-search` (pi agent: `pi install npm:pi-free-search -l`)
- **[free-search-core](https://github.com/terry2010/free-search-core)** — the shared engine library everything here is built on: 25 search engines, zero dependencies, zero API keys. For developers embedding search in their own tools.

**Host plugin repos** on github.com/terry2010: `claude-free-search` (Claude Code plugin, also serves Codex and Grok marketplaces), `copilot-free-search`, `junie-free-search`, `cline-free-search`, `cursor-free-search`, `vibe-free-search`.

Sibling packages sharing the same engine chain: installing more than one is fine.

## License

MIT
