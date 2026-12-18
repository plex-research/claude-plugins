# Plex Search

Skills and an MCP server connection for [Plex Search](https://plexsearch.com), Plex Research's
biomedical knowledge graph of compounds, targets, diseases, pathways, mechanisms of action,
expression profiles and publications.

## What it provides

- **MCP server `plex`** at `https://plexsearch.com/mcp`: entity resolution (`resolve`), the Plex
  guide agent (`guide_agent`) for exploratory research questions, and the search analyst
  (`search_analyst`) for evidence-grounded analysis of specific entities. Long-running calls run as
  MCP tasks on clients that support them; on other clients `task_result` waits for the result.
- **Skills**
  - `search`: choosing between the guide and the search analyst, parameters, citations.
  - `resolve`: turning names, symbols and external IDs into Plex IDs.
  - `api`: using the Plex Search REST API for batches, tables, scripts and exports.
  - `setup`: connecting in Claude Code, claude.ai or Cowork.

  The MCP server also serves `search` and `resolve` to clients that support Skills over MCP, so
  those clients may list them twice.

## Sign-in

Sign in with your Plex Search account through OAuth when you first connect (in Claude Code, run
`/mcp` and select `plex`). In Claude Code you can instead enter an API key from Plex Search >
Profile > API Key when you enable the plugin; it is stored in your system's secure storage and sent
only to plexsearch.com.

Organizations with their own Plex cell connect to `https://<cell>.plexsearch.com/mcp`; the `setup`
skill explains how.

## Links

- Documentation: https://plexsearch.com/docs
- Privacy policy: https://plexresearch.com/privacy-policy
- Support: support@plexsearch.com
