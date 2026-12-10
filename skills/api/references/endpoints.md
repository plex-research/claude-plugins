# Plex Search REST API: endpoint reference

Base URLs: `https://plexsearch.com/api` (production) and `https://beta.plexsearch.com/api` (beta). Every call needs
the header `x-api-key: YOUR_API_KEY` except `GET /version`.

Versions change often. Check what a host runs with `GET /version`; the API reference at `/api/ui/` on each host
describes the running server; its spec is at `/api/openapi.json`. Last checked against production 10.0.105
(2026-12-03); beta was 10.0.106 and published the same endpoints and categories.

## Contents
1. Resolve: `/suggestions`
2. Search: `/search`
3. Records: `/entity`, `/members`, `/entities`, `/neighbors`
4. Result endpoints: `/evidence`, `/network`, `/connected`, `/export`
5. Metadata: `/version`, `/categories`, `/datasets`
6. Molecules: `/molecule/compare`, `/molecule/match/batch`
7. Agents (chat) and streams: `/chat`, `/stream`
8. Production vs beta
9. Errors

## 1. Resolve: `POST /suggestions`

Body `{"terms": ["<one term>"]}`. Query parameters: `category`, `organism` (targets), `tax_id`, `limit`,
`compact=true` (smaller records), `highlight`, `imap`.

- Send **one term per request**. With several terms the reply holds at most one candidate per term (the top
  match) and `limit` is ignored, so there are no alternatives to choose from. When the terms belong to different
  categories, some come back with no `id` even though each resolves on its own (10.0.105: `["aspirin", "EGFR"]`
  → EGFR only; `["EGFR", "BRAF", "KRAS"]` → all three). Older builds (10.0.97) matched only the first term.
- With one term the reply is a list of candidates, best first; `limit` defaults to 150. Without `compact`:
  `{"id", "match-term", "match-type", "match-field", "match-value", "entity": {...}}`. With `compact=true`:
  `{"match-term", "id", "category", "title", ...}` at the top level, plus a few fields that depend on the
  category (targets: `gene_symbol`, `organism`, `accession`; compounds: `description`, `activity`).
- `match-type`, strongest first: `resolved-definitive` (exact, e.g. a SMILES or a Plex ID), `resolved`, `keyword`,
  `completion` (prefix), `fts` (full text). `match-score` and `match-text` appear only on definitive matches.
- No match: an empty list.
- Accepted inputs: names and aliases, gene symbols, SMILES, InChI, ChEMBL IDs (`CHEMBL941` → imatinib),
  DrugBank IDs (`DB00619` → imatinib), Plex IDs.
- `category=gds` returns RNA-profile records (including Perturb-Seq), and `category=proteomic-profile` returns
  proteomic-profile records, not genes or compounds. Both kinds of record have `entity.category` `"geneset"`;
  see "Gene sets and expression signatures" in section 3.
- `GET /suggestions?terms=...` also works, with the same parameters.

Examples (production and beta): aspirin → `unichem:161671`; imatinib → `unichem:411915`; BRD4 →
`entrezgene:23476`; EGFR (category target) → `entrezgene:1956`; lung cancer → `mondo:0008903`. Disease IDs were
`opentargets:MONDO_...` on older production builds; re-resolve saved IDs that a search rejects.

## 2. Search: `POST /search`

Body: `{"ids": [...]}` or `{"search_id": "<from an earlier search>"}`. Everything else is a **query parameter**:

| Parameter | Meaning |
| --- | --- |
| `limit_categories` | Categories to return; repeat it for several. Honored on 10.0.105 (`limit_categories=target&limit_categories=disease` returned only those two, with `totals` for those two). Builds up to 10.0.97 returned every category anyway, so keep filtering in code as well. |
| `page_size` | Results per category in this page (default 500). |
| `page_token` | Next page; from the previous response. |
| `sim_type` | `sim`, `chem`, `ecfp2`, `ecfp4`, `ecfp6`, `ecfp8`, `maccs`, `pubchem`, `default`; empty string disables analog expansion. |
| `sim_threshold` | 0–1. Each type's default is in `GET /version` → `sim_types_available` (10.0.105: `sim` 0.55, `chem` 0.45, `ecfp4` 0.3, `maccs` 0.7); `sim_noise_floors` gives the value below which a type's similarity is noise. 1.0 = identical compounds only. |
| `sim_limit`, `sim_method` (`tanimoto`, `tversky`, `euclid-sub`), `sim_substructure`, `min_expansion` | Finer similarity control. |
| `find_related=true` | Include the query's own category in the results. |
| `direct_connection_id` | Only results directly connected to this ID. |
| `neighborhood` | Only results in this community. |
| `full` | Entity metadata. |
| `nocache=true` | Recompute (slow). |
| `wait=true` | Answer at once from cache; 404 if the search isn't cached. |
| `imap`, `xf`, `indirect`, `density_expansion`, `ranking_metric` | Advanced. |

`target_id`, `target_category`, `category`, `datasets_filter` and `export_format` are refused here (400); they
belong to the result endpoints (section 4). `limit` is deprecated and ignored (use `page_size`).
`GET /search?ids=...` also runs a search.

Polling: the first replies are 201/202 `{"status", "search_id", "progress", ...}`; send the identical request again
every few seconds until 200. `stream=true` returns `{"stream_id"}` and delivers `search_update` / `search_results`
events on `/stream/{stream_id}`; polling is simpler.

`POST /search/warm` with `{"ids": [...]}` replies 202 `{"status": "warming"}` and starts the computation so a later
search is fast. It is not in the published spec.

200 response:

```json
{"status": 200,
 "results": {"target": [{"id": "entrezgene:5743", "rank": 0.70, "neighborhood": 1, "neighborhood_size": 4073,
                         "direct_connections": 5, "entity": {"id": "...", "category": "target", "title": "...",
                                                             "gene_symbol": "PTGS2", "organism": "Homo sapiens"}}]},
 "totals": {"target": 203}, "search_id": "...", "page_token": "...", "params": {...}, "datasets_used": [...]}
```

`totals` gives the full count per category before `page_size`. Without `limit_categories` a response holds every
category (up to `page_size` rows each, 500 by default; aspirin: 20 categories, about 13 MB). The 200 response
also carries `progress`, `info`, `start_ts` and `ts`.

Expression-signature results come back under the key `gds`. The key `geneset` has held gene-fusion pairs from
cclef (tag `fusion`, e.g. `TP53--WBP11`, `DRD3--ZBTB20`), not expression signatures. To find compounds or
perturbations that mimic a profile (phenocopiers), read `results["gds"]`.

Entity fields by category (examples): compound `smiles`, `inchikey`, `inchi`, `iupac`, `aliases`, `approvals`,
`description`; target `gene_symbol`, `organism`, `tax_id`, `accession`; disease `aliases`, `description`; moa
`mechanism`, `direct`, `efficacy`; gds `drug`, `cell_line`, `concentration`, `regulation`.

## 3. Records

- `GET /entity/{id}`: the stored record. Unknown ID → 400 `{"error": "Unrecognized Plex IDs", "data":
  {"unknown_ids": [...]}}`. Optional `imap`.
- `GET /members/{id}`: list of member IDs of a set (gene set, compound set, pathway). For most gene sets this
  is at most about 200 genes, by design: Plex caps gene sets so that set sizes are similar across the graph. For
  expression signatures they are the top (or bottom) genes after sorting by magnitude / log fold change. No
  request returns more. Takes no `limit` parameter (400).
- `members` in an entity record (a string, e.g. `"4355"`) is the full number of genes that passed the source's
  statistical filter, so it is usually larger than the `/members` list: 4,355 vs 198, 5,968 vs 194,
  10,183 vs 199 in tests; a small set such as `msigdb:M5202` gives 21 and 21. Report `members` as the size of the
  original signature and the `/members` list as the genes Plex uses.
- `POST /entities?partial=true` with a JSON list of IDs returns `{"entities": [...]}`. Not in the published spec;
  prefer `GET /entity/{id}` per ID.
- `GET /neighbors/{id}`: a flat list of every directly connected ID (aspirin: about 24,000), all categories mixed,
  no ranks. An unknown ID returns `[]`, not an error, so resolve IDs first. Takes no `limit` or `category`
  parameter (400). Not in the published spec. For ranked or category-specific neighbors, run a search.

### Gene sets and expression signatures

- **Direction suffixes.** Expression signatures usually come as two IDs, one per direction: `|up` (up-regulated
  genes) and `|dn` (down-regulated genes), e.g. `perturbatlas:Perturb_15370|up` and `…|dn`, `gpsa:D20305|dn`,
  `geo:GDS246|up`. The suffix is part of the ID: the bare ID fails everywhere (`/entity` 400 "Unrecognized Plex
  IDs", `/members` 404, `/suggestions` `[]`). Search each direction as its own ID. Some gene sets have no
  direction from their source (a list of "responding" or "significant" genes); they have no suffix and no
  opposite-direction partner, so don't assume every signature has one.
- **Category labels.** Records found under the search key `gds`, and records from `/suggestions` with
  `category=gds` or `category=proteomic-profile`, have `entity.category` `"geneset"` (gds records carry the tag
  `gds`). Code that filters records on `entity.category == "gds"` finds nothing; use the search result key, or
  the `tags`.

## 4. Result endpoints (take a `search_id`)

Since the 2026-10 API change (PLEX-6260/6261), these take the `search_id` of a search you already ran, never IDs.
The old body `{"search_params": {...}}` returns 400 ("Additional properties are not allowed"). They never start a
search: an unknown or expired `search_id` → 404; one that is not a UUID → 400 ("Invalid search_id format: must
be a UUID"); a search still running → 202 with its `search_id` (send again). Run the search with the settings you
want first; the `search_id` carries them.

- `POST /evidence` `{"search_id", "target_id": "<result id>", "limit"?: n, "datasets_filter"?: [...],
  "direct_connection_id"?, "export_format"?: "csv" | "tsv" | "xlsx"}` →
  `{"paths": [[{"type": "node", "entity": {...}}, {"type": "multiedge", "content": ...}, {"type": "node", ...}]]}`.
  Example: aspirin → (analog salsalate) → PTGS2.
- `POST /network` `{"search_id", "target_category": "disease", "datasets_filter"?: [...],
  "direct_connection_id"?}` → `{"graph": ...}`.
- `POST /connected` `{"search_id", "category": "disease", "datasets_filter"?: ["clinicaltrials"]}` →
  `{"ids": [...]}`.
- `POST /export` `{"search_id", "export_format": "csv" | "tsv" | "xlsx" | "graphml" | "gexf" | "png" | "svg" |
  "eps" | "pdf", "limit"?: n, "labels"?, "direct_connection_id"?}` → the file. Holds every category, `limit` rows
  each; CSV starts with a "Search URL" line, then a header row: Rank, ID, Community, Name, Category, ... For a
  table of chosen categories, build it from `/search` results instead.
- **Export jobs** (10.0.105): add `"as_job": true` to `/export`, or to `/evidence` together with an
  `export_format`, and the reply is 201 `{"job_id", "status": "pending"}` at once. Then
  `GET /export/{job_id}?timeout=<seconds, at most 25>` waits for the job and answers 202 `{"status": "running"}`
  (ask again) or 200 with the file. Asking again for the same export joins the running job. `/evidence` with
  `as_job` but no `export_format` → 400. In a job's CSV the first line read `Search URL,None`.

`datasets_filter` applies only to these endpoints.

## 5. Metadata

- `GET /version` (no key): `version`, `ai_models_available`, `ai_model_default`, `default_search_params`,
  `sim_types_available` (an object: similarity type → default threshold), `sim_noise_floors`,
  `sim_methods_available`, `cpd_fp_types`, and more.
- `GET /categories`: an object keyed by category name (skip `_default`), with `name`, `tab_name`, `description`.
- `GET /datasets`: an object keyed by dataset id (skip `_default`). Works, but isn't in the published spec.

## 6. Molecules

- `POST /molecule/compare` `{"smiles1": "...", "smiles2": "..."}` → maximum-common-substructure comparison:
  `{"status", "content": {"mcs": "<SMARTS>", "image1": "<svg>", "image2": "<svg>"}}`. Optional `align`, `format`,
  `width`, `height`, `highlightColor`. (`molecule1`/`molecule2` → 400.)
- `POST /molecule/match/batch` `{"molecules": ["<smiles>", ...], "query": "<smiles or SMARTS>"}` →
  `{"matches": [<indexes of molecules containing the query>]}`. A substructure filter; not in the published spec.

## 7. Agents (chat) and streams

- `POST /chat?stream=true` (older builds: `POST /search?stream=true`) with body `{"ids"?: [...], "search_id"?: "...",
  "messages": [{"role": "user" | "assistant", "content": "<text>" | [blocks]}]}`. Blocks: `{"text"}`,
  `{"document": {"name", "format", "source": {"bytes"}}}`, `{"image": ...}`, `{"toolUse"}`, `{"toolResult"}`.
  The search parameters `/search` takes (`sim_type`, `sim_threshold`, ...) go in the query string and set the
  search the analyst works on; the search analyst applied them in testing (ECFP4 0.4 on aspirin gave the same
  top 5 as the ECFP4 search).
- Chat query parameters: `agent` (enum `help`, `guide`, `search-analyst`, `coach`; anything else → 400),
  `model`, `temperature`, `top_p`, `top_k`, `use_markdown`, `history_id` (continue a saved conversation),
  `auto_compact`, and web-app parameters (`fork_of`, `fork_base`, `user_node_id`, `parent_node_id`, `resume`,
  `source`). `role` is the deprecated name for `agent`.
- Always pass `agent`. Without it, a request with no `ids` gets `help`, also when it carries only a `search_id`:
  reply 200 `{"status","role","agent":"help","agent_id","content":[{"text"}],"metadata":{...},"stopReason"}`, no
  stream and no search. Its `metadata.system_prompt` is very large; don't print it. `guide` and
  `search-analyst` stream.
- Streaming reply: 201 `{"status": 201, "stream_id": "...", "conversation_id"?, "history_id"?,
  "history_persisted"?}`. The conversation fields appear when the turn belongs to a saved conversation.
  409 when that conversation already has a live turn.
- **Follow-up questions (tested 2026-11-25, production):** resend the whole conversation in `messages`
  (earlier user and assistant turns, then the new question) with the same `search_id` and
  `agent=search-analyst`. The analyst answered in context and re-checked the same search. `history_id` did not
  give memory over the API: the reply's `conversation_id` equalled the `history_id` sent, but a follow-up with only
  the new message (with or without the `search_id`) knew nothing of the earlier turn. A follow-up on the same
  `history_id` sent right after the first turn ends can get 409; it succeeded about 5 s later.
- **The guide does not use `search_id`:** asked about a search by `search_id`, it replied that the conversation
  had no search results, and called no tools. Given the search analyst's earlier answer in `messages`, it said it
  could not find the search behind that answer and told the user to disregard it.
- `GET /stream/{stream_id}` with `Accept: text/event-stream` (or `mode=sse`). Events: `message_start`,
  `content_block_start` (tool calls show as `{"start": {"toolUse": {"name": "fetch_results"}}}`),
  `content_block_delta` (`delta.text`, or `delta.toolUse.input` for tool arguments), `content_block_stop`,
  `message_stop` (`stopReason`: `tool_use` or `end_turn`), `message`, `metadata` (token usage),
  `search_results`, `ping`, `heartbeat`, and `error` / `interrupt` on failure. Several assistant messages arrive;
  the answer is the last one, ending with `stopReason: end_turn`.
- Polling instead of SSE: `GET /stream/{stream_id}?mode=poll` (or `Accept: application/json`) returns an
  **object**, not a bare list:

  ```json
  {"events": [{"type": "message_start", "id": "...", "data": {...}},
              ...,
              {"type": "message_stop", "id": "...", "data": {"stopReason": "end_turn"}}],
   "done": true, "stream_id": "...", "last_event_id": "..."}
  ```

  The event name is in `type` (SSE puts it on the `event:` line) and the payload is under `data`, so read
  `event["data"]["stopReason"]`, not `event["stopReason"]`. Iterate over `reply["events"]`. The answer is
  complete when an event has `type == "message_stop"` and `data.stopReason == "end_turn"`, or when `done` is
  true. Pass the reply's `last_event_id` on the next poll to get only newer events. With `timeout` (seconds, at
  most 25) the server waits for the stream to close before answering: 200 with `done: true` once it has closed,
  202 with `done: false`, `last_event_id` and a `poll_url` while it still runs.
- `GET /stream/probe` (and `GET /network-test/probe`) answer with one SSE `probe` event, so you can tell whether
  `text/event-stream` gets through a proxy. `GET /stream/{id}/sse` is an SSE variant that resumes after a dropped
  connection.
- Stop a turn: `DELETE /stream/{stream_id}` (or a conversation id) → `{"cancelled": true, "turn": ...}`; it also
  stops sub-agents. Optional `turn` precondition (409 if another turn is live); an unknown id → 404.
  `POST /agent/{agent_id}/cancel` is deprecated (it answers 200 even for an unknown id, so it confirms nothing).
- The answer is Markdown with links like `[Aspirin](unichem:161671)` and external source links; statements from
  model knowledge may be wrapped in `<llm-training>...</llm-training>`.

## 8. Production vs beta

Beta runs newer software than production and has at times had different categories, ID schemes and endpoints. At
the last check (2026-12-03: production 10.0.105, beta 10.0.106) the two published the same endpoints and the
same 24 categories, and the resolve tests run on both gave the same results. Don't assume that holds: check
`/version` and `/categories` on the host you use, and resolve IDs there. Beta has returned 504 at night when offline. The same API key works on both.

## 9. Errors

| Status | Meaning |
| --- | --- |
| 400 `Invalid query ID(s)` / `Unrecognized Plex IDs` | ID doesn't exist on this host; resolve it. |
| 400 on a parameter, or "Additional properties are not allowed" | Misspelled, camelCase or retired parameter (e.g. `search_params` on a result endpoint). |
| 401 `Missing credentials` / `Invalid credentials` | No key, or wrong key. |
| 403 "could not be satisfied" (CloudFront page) | Rate limit; back off, use fewer parallel requests. |
| 400 `Invalid search_id format: must be a UUID` | A result endpoint got something other than a `search_id` from `/search`. |
| 404 | Endpoint not on this host; (result endpoints) unknown or expired `search_id`; (`/members`) a gene-set ID without its `\|up` / `\|dn` suffix. |
| 429, 5xx | Retry with backoff; 504 on beta can mean it is offline. |
