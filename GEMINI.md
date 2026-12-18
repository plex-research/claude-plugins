# Plex Search

Connect to the Plex Search scientific research platform via MCP, or call its REST API from code.

## Setup

Install this extension; it registers the Plex MCP server and the Plex Search skills:

```
gemini extensions install https://github.com/plex-research/plex-search
gemini extensions config plex-search   # stores your API key in the system keychain
```

- Production (default): `https://plexsearch.com/mcp`
- Customer cell: set the "Plex MCP URL" setting to `https://<cell>.plexsearch.com/mcp`

Authentication: API key via the `x-api-key` header (the `PLEX_API_KEY` extension setting, or the
`PLEX_API_KEY` environment variable). If the key is unset, requests go out with an empty header and
every tool call returns 401.

## Available Tools

### resolve
Convert entity names to Plex IDs. Required before `search_analyst`, optional before `guide_agent`.

- `terms`: array of names (gene symbols, compound names, SMILES, ChEMBL IDs)
- `category` (optional): `"compound"`, `"target"`, `"gds"` (RNA profiles, includes Perturb-Seq), `"proteomic-profile"` (proteomic profiles, spans `moaa`/`decrypte`)
- `limit` (optional, default 15): most candidates to return for a single term; ignored with several

Category notes:
- `gds` returns expression profile records, not gene targets. There is no separate `gwps`
  category — Perturb-Seq profiles are returned under `gds`.
- `proteomic-profile` returns proteomic profile records, not compound entities
- Look up profiles one compound or gene per call (several terms are refused); if exactly `limit` come
  back, raise `limit`. A compound's name, InChIKey, or Plex ID returns the profiles linked to it
- A gene's symbol or Plex ID with `gds` returns the profiles of that gene's perturbation ("genes
  upregulated by knockdown of TP53"). Keep only records whose `gene_symbol` is that gene. `pert_type` or
  `method` says how it was perturbed: `knockdown`, `siRNA` and `shRNA` are knockdowns, and so are
  Perturb-Seq records (`gwps:` IDs), which have neither. IDs end in `|up` (genes that went up) or `|dn`
  (went down)

Match quality: `resolved-definitive` > `resolved` > `keyword` > `completion` > `fts`

### guide_agent
Exploratory research assistant. Accepts natural language queries, resolves entities internally, runs iterative search loops. Long-running: typically 5–30 minutes, but complex queries may run for hours. **Runs as an MCP task where the client supports it; otherwise returns a task stub — see `task_result`.**

- `query`: natural language research question
- `ids` (optional): pre-resolved Plex IDs
- `limit_categories` (optional): restrict to specific data categories

### search_analyst
Structured analysis over pre-executed search results. Requires valid Plex IDs from `resolve`. All IDs must be same category. Long-running: typically 1–2 minutes, but complex queries may run longer. **Runs as an MCP task where the client supports it; otherwise returns a task stub — see `task_result`.**

- `query`: what to analyze
- `ids`: Plex IDs from resolve
- `sim_threshold` (optional): similarity cutoff (default 0.75 for compounds)
- `sim_type` (optional): `"sim"` (Tanimoto) or `"ecfp4"` (Morgan, threshold ~0.30). Set `""` for exact only.
- `find_related` (optional): discover related entities beyond direct matches

### task_result
Fallback for clients without MCP tasks. Clients on protocol 2026-07-28 with the tasks extension get a task object and the host waits for the result, so they never need this. Otherwise, get the result of a `guide_agent` or `search_analyst` call that returned a task stub (`{"taskId": ..., "status": "working"}`).

- `task_id`: the `taskId` from the task stub
- `wait_seconds` (optional, default and maximum 50): each call waits this long on the server for the result and returns as soon as it is ready
- Call it right away and repeat while it says `"working"`; don't sleep between calls
- After about 10 calls, stop and tell the user the query is still running

## Workflows

**Exploratory**: `guide_agent(query="What targets are associated with EGFR inhibitors?")`

**Structured**: `resolve(terms=["imatinib"], category="compound")` → `search_analyst(query="...", ids=[...])`

## REST API

For data rather than conversation (more than a few entities, tables, files, scripts, exact search settings,
exports), call the REST API at `https://plexsearch.com/api` (or `https://<cell>.plexsearch.com/api`) with the
header `x-api-key: YOUR_API_KEY`. Main endpoints: `POST /suggestions` (resolve one term per request),
`POST /search` (ranked results; repeat the identical request until status 200), `/evidence`, `/network`,
`/connected` and `/export` (take a finished search's `search_id`), and `POST /chat` (the guide or search-analyst
agent). Each host documents its running version at `/api/ui/`. Full reference:
https://github.com/plex-research/plex-search/blob/main/plugins/plex-search/skills/api/references/endpoints.md
