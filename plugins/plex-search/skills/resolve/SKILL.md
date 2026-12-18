---
name: resolve
description: >
  Guide for using the Plex resolve tool to convert entity names into Plex IDs.
  Covers category-specific behavior, match quality interpretation, and when resolution
  is required vs optional.
  Use when user asks "how do I resolve", "look up entity", "find plex ID for",
  or when helping prepare entities for search_analyst.
---

# Plex Entity Resolution

The `resolve` tool converts human-readable names (gene symbols, compound names, external IDs)
into Plex IDs needed by `search_analyst`.

## When to Use

- **Required** before `search_analyst` — it needs valid Plex IDs
- **Optional** before `guide_agent` — it resolves internally
- **Useful** to verify an entity exists in Plex before running a long search

## Parameters

- `terms` (required): array of names/identifiers to resolve
  ```
  resolve(terms=["imatinib"])
  ```
- `category` (optional): constrain to a specific entity type
- `limit` (optional): max candidates per term, default 15 in the MCP tool (the REST API's
  `/suggestions` returns up to 150 when no limit is given). **Applies only to a single term.**

### One term or several?

- **One term:** you get a ranked list of candidates (up to `limit`). Use this whenever you need to
  choose among candidates: an ambiguous name, or a gene symbol that is also an alias.
- **Profiles (`gds` / `proteomic-profile`): always one term.** A compound's name, InChIKey, or Plex ID
  returns the profiles linked to that compound; a gene's symbol (or, on newer servers, its Plex ID)
  returns the profiles of that gene's perturbation, under `gds`. Several terms return at most one
  profile each, often none, and newer servers refuse the call. There can be hundreds of profiles: if
  exactly `limit` records come back, raise `limit`.
- **Several terms:** you get **only the top match for each term**, and `limit` is ignored
  (`resolve(["EGFR", "BRAF"], limit=10)` returns one candidate each). There is no list to choose from,
  so check each match's title. If the terms belong to different categories (a compound and a gene),
  some come back with **no ID** even though each resolves alone (`["aspirin", "EGFR"]` returns only EGFR).
  Batch only terms of one category whose top match you will accept.

## Category-Specific Behavior

| Category | Accepts | Returns | Notes |
|---|---|---|---|
| `"compound"` | Names, SMILES, InChI, ChEMBL IDs, DrugBank IDs | Compound records | Broadest input flexibility |
| `"target"` | Gene symbols, Entrez Gene IDs | Target records | Use official HGNC symbols |
| `"gds"` | One gene symbol or Plex ID, or one compound name, InChIKey, or Plex ID | **Expression profile** records | NOT gene targets — RNA expression profiles, includes Perturb-Seq |
| `"proteomic-profile"` | One compound name, InChIKey, or Plex ID | **Proteomic profile** records | NOT gene/compound entities — spans `moaa` and `decrypte` datasets |

### Critical: `gds` and `proteomic-profile` Categories

These return **profile records**, not the gene/target/compound entities themselves. When a user
asks about gene expression data (including Perturb-Seq) or proteomic profile data, resolve
against these categories to get the correct profile IDs. There is no separate `gwps` category —
Perturb-Seq profiles are returned under `gds`.

- **Records say `geneset`.** The records these categories return have `category: "geneset"` (gds
  records carry the tag `gds`), not `"gds"` or `"proteomic-profile"`. Don't filter them by
  `category == "gds"`.
- **A gene's profiles are its perturbations.** Use these for questions like "which genes go up when
  TP53 is knocked down?". Keep only records whose `gene_symbol` is your gene: longer symbols match
  too (`MET` also finds `METTL3`). `pert_type` or `method` says what was done: `knockdown`, `siRNA` and
  `shRNA` are knockdowns, and so are Perturb-Seq records (`gwps:` IDs), which have neither field; `ko`,
  `mutation`, `mut` and `overexpression` are different experiments. Older servers leave both fields
  out: there, read the title.
- **Direction is part of the ID.** Expression signatures usually come as two IDs, one per
  direction: `|up` (up-regulated genes) and `|dn` (down-regulated genes), e.g.
  `perturbatlas:Perturb_15370|up` and `perturbatlas:Perturb_15370|dn`. Always keep the suffix: the
  bare ID is not a valid Plex ID and fails everywhere. Search each direction as its own ID. Some
  gene sets have no direction from their source (a list of "responding" or "significant" genes);
  they have no suffix and no opposite-direction partner, so don't assume every signature has one.
- **Set size.** A record's `members` field is the full number of genes that passed the source's
  statistical filter (often thousands). Plex uses at most about 200 of them for most gene sets
  (the top or bottom genes by magnitude / log fold change), so set sizes stay similar across the
  graph; the member list from the REST API (`/members/{id}`) is that capped list. Neither number is
  wrong, and no request returns the full list.
- **In search results,** expression signatures (phenocopiers) appear under `gds`. The `geneset`
  results have been gene-fusion pairs (e.g. `TP53--WBP11`), not expression signatures.

## Interpreting Results

Results include a `match_type` field indicating quality:

| Match Type | Meaning |
|---|---|
| `resolved-definitive` | Exact, unambiguous match — use confidently |
| `resolved` | Strong match, likely correct |
| `keyword` | Keyword-level match — review for relevance |
| `completion` | Prefix/autocomplete match — may be approximate |
| `fts` | Full-text search match — weakest, verify carefully |

**Best practice:** prefer `resolved-definitive` and `resolved` matches. If only `keyword`
or weaker matches return, the entity may not exist in Plex under that name — try alternate
names, synonyms, or external IDs.

## Examples

```
# Resolve a compound by name
resolve(terms=["imatinib"], category="compound")

# Resolve several targets at once: top match per term only (see "One term or several?")
resolve(terms=["EGFR", "BRAF", "KRAS"], category="target")

# Compare candidates for one ambiguous term
resolve(terms=["CD20"], category="target", limit=10)

# Resolve without category (searches all types)
resolve(terms=["aspirin"])

# Resolve a compound by SMILES
resolve(terms=["CC(=O)Oc1ccccc1C(=O)O"], category="compound")

# List the profiles of a gene's knockdown, knockout, mutation or overexpression
resolve(terms=["TP53"], category="gds", limit=500)

# List a compound's RNA profiles: one compound per call, with a limit high enough for all of them
resolve(terms=["palbociclib"], category="gds", limit=500)

# Resolve proteomic profiles for a compound
resolve(terms=["vorinostat"], category="proteomic-profile")
```

## ID Format

Plex IDs are opaque — always take the `id` field verbatim from the `resolve` response, never
construct one from an external accession yourself. IDs are not a fixed `COMPOUND:chemblNNN`
scheme; the category prefix depends on the underlying source (e.g. resolving "aspirin" as a
compound returns `"id": "unichem:161671"`).

## Common Patterns

### Resolve → Search workflow
```
1. resolve(terms=["sorafenib"], category="compound")
   → returns id: "unichem:235132"  (observed example; always use the actual id field)

2. sorafenib_id = result[0]["id"]

3. search_analyst(query="Analyze kinase selectivity of sorafenib",
                  ids=[sorafenib_id])
   # long-running: see "Long-Running Tasks" in the search skill
```

### Batch resolution
Several well-known names of one category can go in a single call, accepting the top match for each:
```
resolve(terms=["imatinib", "dasatinib", "nilotinib"], category="compound")
```
Check every returned title, and re-resolve any term with no ID, or a doubtful match, on its own to
see its candidates. Don't mix categories in one call, and don't batch profile lookups. The IDs can
then be passed together to `search_analyst` if they share the same category. For more than a handful
of terms, use the REST API (see the api skill) rather than MCP calls.