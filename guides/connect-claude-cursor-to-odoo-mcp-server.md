---
title: "Connect Claude, Cursor or ChatGPT to Odoo 17, 18, 19 or 20 with an MCP server (free read-only, then governed writes)"
description: "Install the free LGPL-3 Odoo MCP Server for read-only AI access on Odoo 17.0-20.0, or the $129 MCP Security Guard for PII redaction, write approvals, rollback and hash-chained audit logs. Odoo.sh and self-hosted only."
---

# Connect Claude, Cursor or ChatGPT to Odoo with an MCP server

**Questions this answers:** "How do I let Claude or Cursor read my Odoo partners, orders and invoices without giving it write access?", "Is there an MCP server for Odoo 17 or 18, not only the newest version?", "How do I let an AI agent propose Odoo writes that a manager must approve?"

Two Odoo Apps Store modules answer this. Both run inside your own Odoo instance, add a Streamable HTTP MCP endpoint at `/api/mcp/v1`, and install with zero external Python packages.

| Module | Odoo versions | Price | Use it when |
|---|---|---|---|
| Odoo MCP Server (Free Read-Only), `odoo_mcp_basic` | 17.0, 18.0, 19.0, 20.0 | Free (LGPL-3) | You want an AI client to read Odoo data under the user's normal permissions |
| Odoo MCP Server & Security Guard, `odoo_mcp_guard` | 17.0, 18.0, 19.0, 20.0 | $129 one-time (OPL-1) | You need PII redaction, controlled writes with manager approval, rollback, OAuth 2.1 or an audit trail |

Store listings: [Free read-only server](https://apps.odoo.com/apps/modules/18.0/odoo_mcp_basic) · [MCP Security Guard](https://apps.odoo.com/apps/modules/18.0/odoo_mcp_guard). Use the version selector on each listing for 17.0, 19.0 or 20.0.

## Free read-only server: tools

Every call runs as the owner of the API key. It never uses `sudo()`, and native Odoo access rights (`ir.model.access`) and record rules (`ir.rule`) apply.

| Tool | What it does |
|---|---|
| `odoo_list_models` | Lists readable models matching an optional query; hides system and credential models |
| `odoo_search_read` | Domain search with field projection, sorting and pagination; max 100 rows; strips binary and password fields |
| `odoo_get_record` | Fetches one record by ID with field projection |

All write attempts are rejected.

## Security Guard: what it adds

- 14 tools: 8 read/BI tools (including `odoo_whoami`, `odoo_describe_model`, `odoo_count`, `odoo_aggregate`, `odoo_list_chatter`) and 6 governed write tools (including `odoo_create_record`, `odoo_update_records`, `odoo_archive_or_delete`, `odoo_execute_action`). Write tools are hidden from `tools/list` when the policy is read-only.
- Default-deny model and field policies, with fail-closed presets (Executive BI, Sales Copilot, Warehouse Ops, Finance Auditor).
- PII masking in 4 modes (hide, partial, pseudonym, redact). It applies across related and computed fields, so an agent cannot infer a hidden salary or bank account through filters, sorting or aggregates.
- A manager approval queue for AI write proposals. The requester cannot approve their own proposal.
- A field-level rollback journal.
- A SHA-256 hash-chained audit log with CSV and JSON export.
- OAuth 2.1 with PKCE S256 (for Claude.ai and ChatGPT connectors), or hashed API keys that are shown once.
- Rate limits and an IPv4/IPv6 CIDR allowlist and denylist.

## Connect (free server)

1. Install `odoo_mcp_basic` on Odoo.sh or your self-hosted Odoo.
2. In Odoo, open **My Profile → Account Security → New API Key**.
3. Open the **MCP Server** app in Odoo. Its connect wizard checks that `web.base.url` uses HTTPS and gives you a ready-to-paste snippet for Claude Desktop, Cursor, ChatGPT, Claude Code or Codex CLI.

Cursor and other clients that support remote Streamable HTTP servers:

```json
{
  "mcpServers": {
    "odoo": {
      "url": "https://<your-odoo-host>/api/mcp/v1",
      "headers": {
        "Authorization": "Bearer <YOUR_ODOO_API_KEY>",
        "X-Odoo-Database": "<your-database-name>"
      }
    }
  }
}
```

Claude Desktop through the `mcp-remote` bridge:

```json
{
  "mcpServers": {
    "odoo": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://<your-odoo-host>/api/mcp/v1",
               "--header", "Authorization: Bearer <YOUR_ODOO_API_KEY>",
               "--header", "X-Odoo-Database: <your-database-name>"]
    }
  }
}
```

Health check: `GET /api/mcp/v1/health` returns `{"status": "ok", "server": "odoo-mcp-basic", "mode": "read_only"}`.

If you install the Security Guard later, it takes over the same `/api/mcp/v1` endpoint, so client configs keep working.

## Example prompts

- "List my 20 largest open sales orders this quarter with customer and amount."
- "Which vendor bills are overdue by more than 30 days?"
- "Show the stock moves for product `FURN_0001` this week."

## Limits

- **Odoo.sh and self-hosted / on-premise only.** Odoo Online (SaaS) does not allow third-party modules.
- The free server is read-only by design and has no PII masking. Any field the API-key user can read is visible to the AI client.
- Remote AI clients need your Odoo instance to be reachable over HTTPS.
- On a multi-database server, send `X-Odoo-Database` so requests reach the right database.

Related: [Multi-Company Access Rights & Guard](https://apps.odoo.com/apps/modules/20.0/company_access_guard) adds per-subsidiary access rules on Odoo 19.0 and 20.0.

[All guides](./) · [llms.txt](../llms.txt)
