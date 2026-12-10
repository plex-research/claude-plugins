---
name: setup
description: >
  Connect to the Plex Search MCP server. In Claude Code, the plugin declares the server and
  walks the user through its URL and sign-in (OAuth, or an optional API key).
  In claude.ai or Cowork, walks through adding Plex as a custom connector.
  Use when user says "set up plex", "connect to plex", "configure plex mcp", or
  needs to add/change their Plex MCP connection.
---

# Plex Search MCP Setup

Connect Claude to the Plex Search platform. The steps depend on where Claude runs:

- **Claude Code** (CLI, IDE, desktop Code tab): the plugin provides the server. See "Claude Code".
- **claude.ai or Cowork**: add Plex as a custom connector. See "claude.ai and Cowork" below.

If you are not sure which one the user is in, ask.

## claude.ai and Cowork

Tell the user to add Plex as a custom connector. Do not try to write a config file.

1. Open **Settings → Connectors** and select **Add custom connector**.
   On a Team or Enterprise plan, an Owner adds the connector for the organization first.
   Members then connect to it from their own Connectors settings.
2. Name: `Plex`. URL: `https://plexsearch.com/mcp`, or `https://<cell>.plexsearch.com/mcp`
   if their organization has its own cell (see "Cell-Specific Examples").
3. Select **Add**, then **Connect**, and sign in to Plex when the browser asks.
   Custom connectors use OAuth. An `x-api-key` header is not supported here.
4. In a chat, turn on the Plex connector in the tools menu, then verify as described in
   "Verify Connection".

## Claude Code

The `plex-search` plugin declares the Plex MCP server itself (server name `plex`), so there is
no config file to edit.

1. The plugin connects to `https://plexsearch.com/mcp`. When the user enables it, Claude Code asks
   for one optional value:
   - **Plex API key (optional)**: leave it empty to sign in with OAuth (recommended). Only for
     a machine that can't open a browser, the user pastes the key from Plex Search >
     Profile > API Key. Claude Code stores it in the system's secure storage and sends it as
     the `x-api-key` header. Do not ask for the key in the chat, and do not read or print it.
2. With no API key, tell the user to run `/mcp`, select `plex`, and sign in to Plex in the
   browser.
3. If the user's organization has its own cell, add that server too:
   `claude mcp add --transport http plex-<cell> https://<cell>.plexsearch.com/mcp`, then `/mcp`
   to sign in. Use the cell's server for that organization's data.

## Verify Connection

Test with:

```
Use the plex resolve tool to look up "aspirin"
```

If the resolve tool returns results, setup is complete.

## Cell-Specific Examples

| Organization | Cell | MCP URL |
|---|---|---|
| Default (production) | — | `https://plexsearch.com/mcp` |
| Acme Corp | `acme` | `https://acme.plexsearch.com/mcp` |

Replace with the customer's actual cell name. The cell name is provided during onboarding.
