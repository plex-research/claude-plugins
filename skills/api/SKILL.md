---
name: api
description: >
  How to use the Plex Search REST API (plexsearch.com/api, or beta) correctly, and
  when to use it instead of the Plex MCP tools. Use it when Plex work is data rather than conversation: batches or
  loops over entities, tables or files, scripts, notebooks or pipelines, exact search settings (categories, top N,
  sim_type, sim_threshold), set members, evidence paths, exports, or checking an AI answer against Plex's ranked
  results, or sending a question to the Plex guide or search-analyst agent from code. Also use it when the user
  mentions the Plex API or a Plex API key, or asks to update old Plex client code (plex.search, plex.resolve,
  simType). Not needed for one conversational Plex question.
---

# Plex Search REST API

Plex Search is a biomedical knowledge graph (compounds, targets, diseases, pathways, MOAs, RNA profiles,
publications and more). It is reachable two ways, and picking the wrong one is the most common mistake:

- **REST API** (`https://plexsearch.com/api`): structured JSON for code. Fast, exact, repeatable, scales to
  thousands of entities.
- **MCP server** (`https://plexsearch.com/mcp`, tools `resolve`, `guide_agent`, `search_analyst`, `task_result`
  and others; in a session they may be named `mcp__plex__*`, `mcp__plex-beta__*` or a connector ID): an AI
  assistant's front end to the same graph. It returns written answers into the conversation.

## Choosing REST or MCP

Use the **REST API** when any of these is true:

- More than about three entities, or the same question repeated over a list.
- The user wants data: IDs, ranks, counts, tables, a file, a chart, or input for further code.
- The work belongs in a script, notebook or pipeline, or must be repeatable.
- Specific settings matter: categories, top N, `sim_type`, `sim_threshold`, paging.
- You need entity records, set members, evidence paths, networks, exports, or the category list.
- You want to check an AI-written Plex answer against the underlying ranked results.
- The user says "API", or is updating code that calls Plex.

Use the **MCP tools** when the user asks one open research question in conversation, wants a written, cited
answer, and nothing needs to be saved or repeated. Even then, the same agents are available over REST (see
"Asking the guide or the search analyst"), which is better when the answer must be saved or asked across many
entities.

Why this matters: MCP results land in the conversation, so looping MCP `resolve` or `search_analyst` over a list is
slow, burns context and leaves nothing reusable. REST results go to files, and the call is deterministic for the
same inputs and data version. Never resolve a list of terms one MCP call at a time: use `resolve_terms` below.
Don't build a table by copying results out of an agent's prose; run the searches yourself and write the rows.

## First: can you reach the API from here?

REST calls need the user's Plex API key, which you never handle. So the REST work is code you write and
the user runs, with their own key, where they have network access and Python with `requests`.
`GET https://plexsearch.com/api/version` needs no key, so you can use it to check that the API is reachable.

When the user wants an answer in the conversation rather than data, use the Plex MCP tools instead, and say
what that costs: no files, fewer results, settings that may not be applied exactly.

## Setup

**Key.** The user's API key comes from the Plex Search web app, **Profile → API Key**, and is sent as the
header `x-api-key`. Keep it secret:

- Don't ask for it in the chat, and don't read, print or copy it from anywhere on the machine.
- In code you write, use the placeholder `YOUR_API_KEY` and tell the user to put their key in place of it, or
  supply it however they keep secrets.
- Never put a key in a URL (the `api_key` query parameter exists; don't use it) or on a command line.

**Hosts.**

| Host | Base URL | When |
| --- | --- | --- |
| Production | `https://plexsearch.com/api` | Default. Always for customer-facing work. |
| Beta | `https://beta.plexsearch.com/api` | When the user asks for beta. Newer software, and sometimes different data, IDs and behavior. Has gone offline at night (HTTP 504). |
| Customer cell | `https://<cell>.plexsearch.com/api` | Only when the user names a cell. |

**Check the version, don't assume it.** `GET /api/version` (no key) reports what a host is running
Behavior changes between releases, so when something here
seems wrong, tell the user and suggest they check the API reference at `/api/ui/` on that host.

## Writing the client code

Write the few calls the task needs with `requests`, following the rules below. Don't download or run
code from elsewhere. If the user wants a ready-made client, point them to the sample client on the
Plex developer page (plexsearch.com/developer) to download and review themselves.

A minimal resolve and search:

```python
import time, requests
BASE = "https://plexsearch.com/api"            # beta: https://beta.plexsearch.com/api
s = requests.Session()
s.headers.update({"x-api-key": "YOUR_API_KEY", "content-type": "application/json"})

def resolve(term, category=None):               # one term per request (rule 2)
    r = s.post(f"{BASE}/suggestions", params={"category": category} if category else None,
               json={"terms": [term]})
    r.raise_for_status()
    return (r.json() or [None])[0]

def search(ids, categories, top=10, **opts):    # options in the query string (rule 4)
    params = {"page_size": top, "limit_categories": list(categories), **opts}
    while True:                                 # 201/202: still computing (rule 6)
        r = s.post(f"{BASE}/search", params=params, json={"ids": ids}, timeout=120)
        if r.status_code == 200:
            data = r.json()
            break
        if r.status_code not in (201, 202):
            r.raise_for_status()
        time.sleep(3)
    data["results"] = {c: v[:top] for c, v in (data.get("results") or {}).items() if c in categories}  # rule 9
    return data                                  # keep data["search_id"] for evidence/export (rule 13)
```

**One search per entity.** Passing several IDs to one search request runs a single
*combined* search with one joint ranking. When the user wants results for each entity (top targets of each of
8 drugs), run one search per ID.

Every client call returns plain dicts and lists, so save large results to a file and summarize them rather than
printing raw JSON into the conversation.

**Code you hand to the user must run on its own.** Put the calls they need in their script, not in a
file that only exists in this session.

**Long jobs.** First searches of rarely searched IDs can take minutes each, and an agent takes minutes per
question. Write the work as a script that prints a line per entity as it finishes and appends each finished
result to a file (skipping entities already in it when rerun), and run anything likely to exceed two minutes in
the background, so a slow or stuck request never leaves you waiting with no output or loses finished work. The client gives up on one search after 30 minutes
(use a generous client-side timeout).

## Rules the API enforces

These held on production and beta at the time of writing. If one fails, check `/api/version` and the live
OpenAPI spec, and tell the user.

1. **Plex IDs come from a lookup, never from your memory.** IDs look like `unichem:161671` (aspirin),
   `entrezgene:23476` (BRD4), `mondo:0008903` (lung cancer). Old forms such as `chembl:CHEMBL25` or
   `compound:CHEMBL25` return 400. ID schemes change between releases and can differ between hosts, so resolve
   on the host you will search, and re-resolve IDs saved from an older run if a search rejects them.
2. **Resolve one term per request.** `POST /api/suggestions` with several terms returns at most the top match
   per term and ignores `limit`, and when the terms are of different categories some come back with no `id`
   (`["aspirin","EGFR"]` on 10.0.105 returns only EGFR; older builds matched only the first term). One term
   per request resolves every term and returns the full candidate list (150 by default). Optional query
   parameters: `category` (e.g. `compound`, `target`, `disease`), `organism` (targets), `limit` (candidates),
   `compact=true`.
3. **Check match quality.** Each match has `match-type`, strongest first: `resolved-definitive`, `resolved`,
   `keyword`, `completion` (prefix), `fts` (full text). Look at the title of anything weaker than `keyword`;
   pass `category` when a term is ambiguous.
4. **Search options go in the query string; the JSON body holds only `ids` (or `search_id`).** Options in the
   body are silently ignored.
5. **Parameter names are snake_case.** `sim_type`, `sim_threshold`, `limit_categories`, `page_size`,
   `find_related`. camelCase (`simType`) returns 400. Unknown body fields (e.g. `instructions`) are ignored
   without an error.
6. **Searches are asynchronous.** `POST /api/search` returns 201 or 202 while computing: send the same request
   again every few seconds until 200. Cached searches return in under a second; a first search takes seconds,
   sometimes minutes for rarely searched IDs. `nocache=true` forces recomputation (slow; avoid).
   `POST /api/search/warm` with `{"ids": [...]}` starts computing ahead of time (202, not in the spec).
7. **Response shape.** `{"results": {category: [item, ...]}, "totals": {category: n}, "search_id", "page_token"}`.
   Each item has `id`, `rank`, `neighborhood`, `neighborhood_size`, `direct_connections` and `entity`
   (fields vary by category; the name is `entity.title`, not `name`; there is no `ordinal`).
8. **Paging.** Repeat the request with `page_token=<value from the last page>` in the query string.
   `search_id` in the body instead of `ids` reuses a finished search.
9. **Categories: ask for them, and filter in your code too.** Valid names come from `GET /api/categories` and
   can differ by host and release. Production 10.0.105 honors `limit_categories` (repeat it for several), which
   keeps responses small; builds up to 10.0.97 returned every category whatever it said, so also keep only the
   categories you want in code. Category names are singular: `target`, not `targets`. Expression signatures
   (phenocopiers) come back under the key `gds`; `geneset` has held gene-fusion pairs (see
   `references/endpoints.md`, "Gene sets and expression signatures").
10. **Similarity settings change the results, so don't choose them silently.** By default, compound searches
    include structurally similar compounds, so a compound's top targets can come from its analogs. For aspirin,
    the default puts ESR2 and ESR1 on top; `sim_type=ecfp4&sim_threshold=0.4` puts PTGS2 and PTGS1 there; turning
    expansion off (`sim_type=` empty, or `sim_threshold=1.0`) can leave only a few targets (gefitinib: 2).
    Options: `sim_type` = `sim`, `chem`, `ecfp2`–`ecfp8`, `maccs`, `pubchem`, or empty; ECFP4 thresholds around
    0.3–0.4 are typical. When `sim_threshold` is omitted the API uses 0.55 for `sim`. The Plex web app overrides it with 0.75,
    a better starting point. Rule: for compound searches pass `sim_threshold=0.75` unless the user names
    other settings, their old code set them, or the instructions for the task specify them. Always say which settings you used, and if the results
    look dominated by analogs (or too sparse), say so and offer an alternative (e.g. ECFP4 at 0.4, or expansion
    off) rather than switching on your own.
11. **Rank is not potency.** `rank` reflects how much connected evidence supports a result. Scores are not
    comparable across categories, and the query's own category is left out unless `find_related=true`.
12. **Be gentle.** Use at most 4 parallel requests. HTTP 429, 5xx, or a 403 page
    saying the request "could not be satisfied" (CloudFront) mean back off and retry.
13. **Evidence, network, connected and export take a `search_id`.** Run the search first, then send its
    `search_id` (same similarity settings as the search you are following up). These endpoints never start a
    search: the old body `{"search_params": {...}}` returns 400, an unknown or expired `search_id` returns 404
    (400 if it isn't a UUID), and 202 means the search is still running. Their parameters (`target_id`,
    `export_format`, ...) are refused by `/search`.

## Other endpoints

| Need | Call |
| --- | --- |
| Stored record for one ID | `GET /api/entity/{id}` (400 with `unknown_ids` if it doesn't exist) |
| Members of a gene set or compound set | `GET /api/members/{id}` (list of IDs; for most gene sets at most about 200, the top genes Plex uses, while the record's `members` field is the full size of the source signature; no request returns more). Expression-signature IDs end in `\|up` or `\|dn` and fail without it |
| Path from query IDs to one result | `POST /api/evidence` `{"search_id", "target_id", "limit"?, "datasets_filter"?}` |
| Network or connected entities by category | `POST /api/network` `{"search_id", "target_category"}` / `POST /api/connected` `{"search_id", "category", "datasets_filter"?}` |
| CSV, TSV or Excel file of results | `POST /api/export` `{"search_id", "export_format": "csv" \| "tsv" \| "xlsx", "limit"?}` (every category) |
| Category list | `GET /api/categories` |
| Structure comparison | `POST /api/molecule/compare` (`smiles1`, `smiles2`) |

Full request and response details, more endpoints that work but aren't in the published spec (`/neighbors/{id}`,
`/entities`, `/molecule/match/batch`, `/search/warm`, `/datasets`), and production/beta differences:
`references/endpoints.md`. Read it before using an endpoint not covered above.

## Asking the guide or the search analyst

Plex has written-answer agents, the same ones behind the MCP tools `guide_agent` and `search_analyst`. Use
`POST /api/chat` (mechanics below) to send them a prompt and read the final answer as text.

| Agent | Use it when | How |
| --- | --- | --- |
| Search analyst | The question is about specific Plex IDs ("primary targets of this compound") | `agent=search-analyst`, body `{"ids": [...], "messages": [...]}` |
| Search analyst, on a search you ran | You already ran a search with the settings you want and have its `search_id` | `agent=search-analyst`, body `{"search_id": ..., "messages": [...]}` |
| Guide | A free-form question with no IDs; it resolves names and runs its own searches | `agent=guide`, body `{"messages": [...]}` |

- **When you need both data and a written answer, search first, then ask about that search.** Run `search()`
  with the settings you want, save its rows, then ask the search analyst with that search's `search_id`. The
  analyst works from exactly that search, so its prose and your table come from the same results and settings.
  Asking with `ids` instead runs a fresh search inside the agent; that matches only if you pass the same settings.
- **Follow-up questions: resend the conversation.** The server keeps no memory between calls, so a follow-up
  ("which of those has the most direct evidence?") must carry the earlier turns: send `messages` with every
  earlier user question and assistant answer, then the new question. Keep the same `search_id` (or `ids`) and the
  search analyst for the whole conversation. The `history_id` parameter does not replace this: in tests, a
  follow-up sent with only a `history_id` had no memory of the earlier turn.
- **Follow-ups about a search go to the search analyst, not the guide.** The guide can't see a `search_id` (it
  answers that there are no search results) and, given the analyst's earlier answer, disowns it. Use the guide
  only for a new free-form question it answers with its own searches.
- **Don't use the server's own default agent.** Without `ids` and without `agent=`, the server answers with its
  `help` agent, which never searches and answers from model knowledge, sometimes with invented IDs. Always pass
  `agent=guide` (or `agent=search-analyst`).
- **Similarity settings.** The search analyst takes `sim_type` / `sim_threshold` as URL parameters, like a
  search, and analyzes a search run with them; with a `search_id`, it analyzes that search as it was run. The
  guide picks its own settings, so for the guide state them in the question ("Use ecfp4 similarity with a
  threshold of 0.4").
- Expect one to a few minutes per question. The answer is Markdown with Plex ID links, and may mark statements
  from the model's general knowledge with `<llm-training>…</llm-training>`. Agents may ignore a requested output
  format (e.g. JSON), so parse their answer defensively; for a repeatable pipeline, prefer `search()` plus your own
  analysis.

The mechanics:

1. `POST /api/chat?stream=true&agent=<guide|search-analyst>` (older servers: `POST /api/search?stream=true`) with
   body `{"ids" or "search_id": ..., "messages": [{"role": "user", "content": "<question>"}]}` (no `ids` or
   `search_id` for the guide). Always pass `agent`: without it, a request with no `ids`, even one with a
   `search_id`, goes to `help`. `content` may be a string or a list of blocks (`{"text": ...}`, documents,
   images). Search parameters such as `sim_type` go in the query string. The reply is 201 with a `stream_id`.
   For a follow-up, put the earlier turns in `messages` (user, assistant, …, then the new user question). A 409
   means that conversation still has a turn running; wait a few seconds and retry.
2. Read `GET /api/stream/{stream_id}` with `Accept: text/event-stream`. The agent writes several messages
   (planning, tool calls). The answer is the text of the last assistant message: collect `content_block_delta`
   text after each `message_start`, and stop at a `message_stop` whose `stopReason` is `end_turn`.
   `content_block_start` events with `toolUse.name` show the searches it runs.
   Where event streams are blocked, poll `GET /api/stream/{stream_id}?mode=poll&last_event_id=...` instead.
   A poll returns an object, `{"events": [...], "done", "stream_id", "last_event_id"}`; each event has the name
   in `type` and the payload under `data`, so the end is an event with `type == "message_stop"` and
   `data.stopReason == "end_turn"` (or `done: true`). Code that looks for `stopReason` at the top of an event
   never sees the end and polls forever.
3. `DELETE /api/stream/{stream_id}` stops the turn and any sub-agents.
   `POST /api/agent/{agent_id}/cancel` is deprecated.

## When this skill is out of date

The API reference at `/api/ui/` on each host describes the running server. If the user reports that a
rule above no longer matches it, believe their report, adjust the code, and say which rule changed.
