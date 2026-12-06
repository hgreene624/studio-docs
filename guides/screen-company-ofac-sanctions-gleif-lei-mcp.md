---
title: "Screen a company against OFAC, UN, UK and EU sanctions lists and resolve its GLEIF LEI from Claude or Cursor (MCP)"
description: "One MCP call: official company registry lookup, GLEIF LEI ownership tree and OFAC/UN/UK FCDO/EU sanctions candidates, pay-per-event with $0 on misses."
---

# Screen a company against OFAC, UN, UK and EU sanctions lists from an AI agent

**Question this answers:** "Is this counterparty a real registered company, who owns it, and does it (or its parent) appear on a sovereign sanctions list?" — asked from Claude, Cursor, n8n or any MCP client, without building your own list ingestion.

Server: [KYB Company Registry, GLEIF LEI & OFAC Sanctions Screening MCP](https://apify.com/hgreene624/transatlantic-kyb-sanctions) · [Glama connector](https://glama.ai/mcp/connectors/io.github.hgreene624/transatlantic-kyb-sanctions)

## Tools and what each costs

| Tool | Use it for | Price (charged only on a result) |
|---|---|---|
| `run_kyb_dossier` | Registry match + optional GLEIF Level 2 ownership tree + optional sanctions candidates in one call | sum of the parts below |
| `lookup_company_registry` | Official registries: France, UK, Norway, Finland, GLEIF, US SEC | $0.015 per query with at least 1 match; $0 on miss |
| `get_lei_ownership_tree` | 20-character LEI or name to direct parent, ultimate parent, children, reporting exceptions | +$0.010 ownership add-on |
| `screen_sanctions_lists` | Explainable fuzzy-match candidates vs OFAC, UN, UK FCDO, EU lists | $0.018 per entity, charged once even with related-party screening; waived on partial list failure |
| `check_eu_vat_single` | Single on-demand EU VIES VAT check (no bulk lists) | $0.008 on a definitive verdict; $0 on throttling |

## Connect (Claude Desktop, Cursor, Windsurf, Claude Code)

```json
{
  "mcpServers": {
    "transatlantic-kyb-sanctions": {
      "type": "streamable-http",
      "url": "https://hgreene624--transatlantic-kyb-sanctions.apify.actor/mcp",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_TOKEN>" }
    }
  }
}
```

Or through the Apify MCP gateway: `https://mcp.apify.com?tools=hgreene624/transatlantic-kyb-sanctions`.

## Example prompts

- "Run a KYB dossier on `Siemens AG` with the ownership tree and sanctions screening of related parties."
- "Resolve LEI `7LTWFZYICNSX8D621K86` and show its ultimate parent."
- "Screen `Rosneft` against OFAC and EU lists with min match score 85 and explain each candidate."

## Batch use (no MCP)

Run the Actor with a list of company names through the [Apify API](https://docs.apify.com/api/v2) or schedule it in [Apify Console](https://console.apify.com); results land in a dataset (JSON, CSV, Excel).

## Honest limits

- Sanctions output is an **informational candidate list with score breakdowns, not a compliance determination**. A human must review hits.
- Registry coverage is FR, UK, NO, FI, GLEIF and US SEC only. No Germany Handelsregister, no paid data vendors.
- Personal data is minimized (officer birth dates, sole-trader addresses) for GDPR.
- Free self-hosted alternatives exist (offline sanctions mirrors). This server is the better fit when you want hosted, per-call billing with live official registry lookups and no list maintenance.

[All servers](../mcp/) · [llms.txt](../llms.txt)
