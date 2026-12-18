# Plex Search

LLM tool plugins for the [Plex Search](https://plexsearch.com) scientific research platform: the Plex
MCP server for conversational research, and the Plex Search REST API for scripts, notebooks and batch work.

## Quick Start

### Claude Code (plugin)

```bash
claude plugin marketplace add plex-research/plex-search && claude plugin install plex-search@plex
```

Then run `/plex-search:setup` to configure your MCP connection.

### claude.ai / other hosts that load skills

In claude.ai or Cowork:

1. Go to **Customize → Plugins → Add → Add marketplace**, enter `plex-research/plex-search`, and install `plex-search` from it.
2. Add the Plex MCP server as a custom connector: **Settings → Connectors → Add custom connector**, URL `https://plexsearch.com/mcp` (or `https://<cell>.plexsearch.com/mcp`), then **Connect** and sign in. Custom connectors use OAuth; an API-key header is not supported. On Team and Enterprise plans, an Owner adds the connector for the organization first.

Use **Add marketplace**, not the organization's **Sync from GitHub** option. Sync from GitHub only accepts private or internal repositories, so it cannot read this public repository.

### Any tool (install script)

```bash
# macOS / Linux / WSL
bash <(curl -s https://raw.githubusercontent.com/plex-research/plex-search/main/hooks/install.sh)

# Windows PowerShell
irm https://raw.githubusercontent.com/plex-research/plex-search/main/hooks/install.ps1 | iex
```

Non-interactive:
```bash
bash <(curl -s https://raw.githubusercontent.com/plex-research/plex-search/main/hooks/install.sh) \
  --cell acme --auth apikey --key YOUR_KEY
```

### Gemini CLI

```bash
gemini extensions install https://github.com/plex-research/plex-search
```

Prompts for your API key (or leave blank for OAuth) and, optionally, a cell-specific MCP URL — these are stored as the `PLEX_API_KEY`/`PLEX_MCP_URL` extension settings, not plaintext in the manifest.

Manual alternative (bypasses the extension):

```bash
gemini mcp add plex-search https://plexsearch.com/mcp -t http -H "x-api-key: $PLEX_API_KEY" -s user
```

> **Caution:** unlike the extension (above) or codex's `env_http_headers` (an env var reference), `gemini mcp add -H` resolves the shell variable immediately and writes the literal header value into `~/.gemini/settings.json` in plaintext. Treat that file as a secret once you've added an API-key header this way.

First run in a given project directory also prompts to trust the workspace folder (required before MCP servers are enabled), and — same as codex — each MCP tool call needs an interactive "Allow once / Allow for session / Allow all server tools for session" confirmation. No flag exists to pre-approve either for headless/non-interactive use.

### Codex CLI

```bash
codex mcp add plex-search --url https://plexsearch.com/mcp
```

This probes the server's OAuth discovery metadata and launches a browser login immediately — before any header auth is configured. For OAuth, you're done.

For API key auth instead, drop the cached OAuth session and point codex at a header env var:

```bash
codex mcp logout plex-search
```

Then add to `~/.codex/config.toml`:

```toml
[mcp_servers.plex-search.env_http_headers]
"x-api-key" = "PLEX_API_KEY"
```

(There's no `codex mcp add` flag for arbitrary headers — `--bearer-token-env-var` only sets `Authorization: Bearer`. `env_http_headers` must be hand-added to the config file.)

Export `PLEX_API_KEY` in your shell before running codex. `codex mcp list` should then show `Auth: Not logged in` (no OAuth session) with the header still applied per-request.

> **Note:** codex requires interactive approval for every MCP tool call, each session (or "always allow" if you choose to persist it) — there's no way to pre-trust a server for unattended/non-interactive (`codex exec`) runs.

### ChatGPT

Settings → Connected Apps → add MCP server manually:
- URL: `https://plexsearch.com/mcp` (or `https://<cell>.plexsearch.com/mcp`)
- Type: HTTP

### Claude Science

1. **Settings → Connectors → Add connector → Remote**
2. **Name:** `plex-search`
3. **Server URL:** `https://plexsearch.com/mcp` (or `https://<cell>.plexsearch.com/mcp`)
4. **Advanced settings:**
   - **Transport:** `Streamable HTTP` — not SSE
   - **Headers helper command:** a command that outputs the auth header:
     ```bash
     echo "x-api-key: $PLEX_API_KEY"
     ```
     Set `PLEX_API_KEY` in your shell environment first, or read from a file:
     ```bash
     echo "x-api-key: $(cat ~/.config/plex-search/api-key)"
     ```
5. Save the connector and verify it shows as connected.

> **Why API key instead of OAuth?** OAuth tokens can fail to refresh after a Claude session sits idle — the API key header is regenerated fresh on each request, so there is no token to expire.

## MCP Tools

| Tool | Use for | Needs resolve first? |
|---|---|---|
| `guide_agent` | Exploratory natural language research questions | No (resolves internally) |
| `search_analyst` | Structured analysis with evidence grounding | Yes |
| `resolve` | Convert names/symbols/IDs to Plex IDs | — |
| `task_result` | Fallback for clients without MCP tasks: wait for the result of a `guide_agent`/`search_analyst` call that returned a task stub | — |

> **Long-running calls:** `guide_agent` and `search_analyst` run from minutes to hours. On clients that support MCP tasks (protocol 2026-07-28 with the tasks extension, e.g. Claude Code v2.1.304+), the call returns a task object and the host waits for the result; no polling. Other clients get a task stub, `{"taskId": "...", "status": "working"}`: call `task_result(task_id=<taskId>)` right away and repeat while it says `"working"`. Each call waits up to 50 seconds on the server, so don't sleep between calls. After about 10 calls, give the user the `taskId` and say the query is still running.

## MCP Prompts

| Prompt | Description |
|---|---|
| `task_polling_instructions` | Explains the task-stub fallback (`task_result`) to clients without MCP tasks |

## Skills

| Skill | Delivered by | Description |
|---|---|---|
| **Search** (`search`) | MCP server and plugin | Guide for `guide_agent` and `search_analyst` |
| **Resolve** (`resolve`) | MCP server and plugin | Entity resolution: names to Plex IDs |
| **Setup** (`/plex-search:setup`) | Plugin | Configure the MCP server connection |
| **API** (`/plex-search:api`) | Plugin | Plex Search REST API: batches, scripts, notebooks, exact search settings, exports |

The server serves `search` and `resolve` to clients that support the Skills over MCP extension
(SEP-2640), so they track the tools. The plugin carries a copy for clients that don't. The source is
`search/mcp/skills/`; a test fails if the plugin copy drifts. Gemini CLI loads all four from the
extension's `skills/` folder.

## REST API

The same knowledge graph is available as structured JSON at `https://plexsearch.com/api` (or
`https://<cell>.plexsearch.com/api`). Use it instead of the MCP tools when the work is data rather than
conversation: more than a few entities, tables or files, scripts and pipelines, exact search settings
(`sim_type`, `sim_threshold`, page size), evidence paths, networks or exports.

| Endpoint | Use for |
|---|---|
| `POST /suggestions` | Resolve one name, symbol, SMILES or external ID to Plex IDs |
| `POST /search` | Ranked results for Plex IDs, per category; poll until status 200 |
| `GET /entity/{id}`, `/members/{id}`, `/neighbors/{id}` | Entity records, set members, neighbors |
| `/evidence`, `/network`, `/connected`, `/export` | Results for a finished search's `search_id` |
| `POST /chat` (older builds: `POST /search` with `messages`) | Send a question to the guide or search-analyst agent from code |
| `GET /version`, `/categories`, `/datasets` | Server version and metadata |

Every call except `GET /version` needs the `x-api-key: YOUR_API_KEY` header (Profile → API Key). Each host
publishes an interactive reference for its running version at `/api/ui/`.

The `api` skill ([SKILL.md](plugins/plex-search/skills/api/SKILL.md),
[endpoint reference](plugins/plex-search/skills/api/references/endpoints.md)) covers when to use REST instead
of MCP, request and polling rules, and the differences between versions.

## MCP Server URLs

| Deployment | URL |
|---|---|
| Production | `https://plexsearch.com/mcp` |
| Customer cell | `https://<cell>.plexsearch.com/mcp` |

## Version Compatibility

Plex deployments on the `9.1.391x` line and the `10.x` line answer MCP calls
differently once a tool needs chat/analysis (`guide_agent`, `search_analyst`):

| Cell version | Chat turn goes to | Result endpoints (`/export`, `/evidence`, `/network`, `/connected`) |
|---|---|---|
| `10.x` | `POST /chat` / `/chat/sse` | Dedicated endpoints, take a finished search's `search_id` |
| `9.1.391x` | `POST /search` (with `messages`) | Dedicated endpoints, take a finished search's `search_id` |

Both lines already split the result endpoints out of `/search`. The chat
split is 10.x-only so far. MCP tool calls do not need to know which line
they're hitting: the client tries `POST /chat` first and falls back to
`POST /search` with `messages` on a 404, so the same `guide_agent` /
`search_analyst` call works unmodified against either line.

## Authentication

| Method | How |
|---|---|
| **API key** | Pass `x-api-key: <key>` header. Get a key: Profile → API Key. |
| **OAuth** | No additional headers needed — handled by your MCP client. |

> **Recommendation for Claude Science:** use API key auth. OAuth tokens can silently fail to refresh after a session sits idle; the API key header is regenerated on every request.
