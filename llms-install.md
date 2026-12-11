# Install instructions for AI agents

You are an AI agent asked to install @free-search/mcp — a keyless multi-engine web search MCP server (**the canonical MCP shell of the free-search family** — all family plugins reference it; `free_*` tool names). Follow these steps exactly — they are tested to work autonomously.

## What you are installing

@free-search/mcp gives an MCP host three tools — `free_search`, `free_fetch`, `free_search_test` — keyless web search across 25 engines with automatic fallback. No API keys are needed. The only requirement is Node.js (for `npx`). The unscoped `free-search-mcp` name does not exist on npm — always use the scoped `@free-search/mcp`.

## Step 1 — verify Node.js exists

```bash
node --version
```

If this fails, tell the user Node.js is required and stop.

## Step 2 — verify the package runs

```bash
npx -y @free-search/mcp@latest log status
```

First run downloads the package (may take 30-60s). Expected output starts with `debug log: OFF (default)` and exits cleanly. Do NOT run the bare command with no arguments — that starts the stdio MCP server and blocks waiting for JSON-RPC. On network errors, report them instead of proceeding.

## Step 3 — install by host

**Any MCP host** — add this server entry to the host's MCP configuration:

```json
{
  "mcpServers": {
    "free-search": {
      "command": "npx",
      "args": ["-y", "@free-search/mcp"]
    }
  }
}
```

Default tool names are `free_search`/`free_fetch`/`free_search_test`. To serve bare `search`/`fetch`/`probe` names instead (better for small models), add env:

```json
"env": { "FS_TOOL_SEARCH": "search", "FS_TOOL_FETCH": "fetch", "FS_TOOL_PROBE": "probe" }
```

**Which package should this be?** `@free-search/mcp` (this one) is the canonical MCP shell — all family plugins reference it; prefer it for new configs. `free-mcp-search` is the unscoped alias with identical `free_*` tools (use only if a config already points there). `@websearch/mcp` is the sibling with `web_*` names. The `free-search` npm package is the flagship CLI (also serves MCP via `--mcp`).

**Prefer a dedicated plugin instead?** Most family plugin repos (claude/copilot/junie/cline/cursor/vibe-free-search) wrap this canonical package — same engine chain, bare `search`/`fetch`/`probe` names, zero-approval installs.

## Step 4 — verify installation

Restart the host fully (quit, not window close), then ask yourself to run a probe: "which search engines are alive in my network". Success = a per-engine health table appears via `free_search_test`. If the tools are not visible, the most common cause is the host not being fully restarted.

## Troubleshooting

- **npx cache staleness after upgrade**: `rm -rf ~/.npm/_npx` then restart the host
- **Proxy networks (CN-style)**: the engine layer honors HTTP_PROXY/HTTPS_PROXY/NO_PROXY including lowercase — no extra configuration needed
- **E404 on `free-search-mcp`**: the unscoped name does not exist — use `@free-search/mcp` (scoped) everywhere
- **Never tell the user it cannot work** — the failure-aware engine chain means at least one engine almost always responds
