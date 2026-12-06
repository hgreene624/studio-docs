---
title: "Pull patent claims, DOCDB family, legal status and US patent litigation for a patent number from an AI agent (MCP)"
description: "Official EPO OPS, USPTO ODP, CourtListener and Federal Register data through one MCP server: claims trees, INPADOC legal events, prosecution/PTA and NOS-830 dockets, from $0.005 per hit."
---

# Patent claims, family, legal status and litigation for a patent number from an AI agent

**Questions this answers:** "What are the independent claims of EP 3 xxx xxx?", "Which family members and legal events exist for this patent?", "Has this US patent been litigated?", "What did the USPTO publish in the Federal Register this week?" — from Claude, Cursor, n8n or any MCP client, using official sources instead of scraped search pages.

Server: [USPTO & EPO Patent Search, Claims, Family & IP Litigation MCP](https://apify.com/hgreene624/uspto-epo-patent-ip-mcp) · [Glama connector](https://glama.ai/mcp/connectors/io.github.hgreene624/uspto-epo-patent-ip-mcp)

## Tools and what each costs

| Tool | Use it for | Price (charged only on live results) |
|---|---|---|
| `search_patents` | Structured search across EPO OPS and/or USPTO ODP by title, abstract, assignee, inventor, CPC, date | $0.005 per returned hit (max 25); $0 on 0 hits |
| `lookup_patent_biblio_claims` | One patent number to biblio, EP/WO independent vs dependent claims, family, USPTO prosecution/continuity/PTA, litigation | $0.005 biblio; $0.010 claims/family; $0.012 prosecution/litigation |
| `get_patent_family_legal_status` | DOCDB family members / equivalents and INPADOC legal events | $0.010 only when data is returned |
| `search_patent_litigation` | CourtListener federal patent dockets (Nature of Suit 830) | $0.012 only when at least 1 docket is returned |
| `search_uspto_federal_register` | USPTO rulemaking, fee notices, PTAB announcements | $0.005 only when at least 1 notice is returned |

## Connect

```json
{
  "mcpServers": {
    "uspto-epo-patent-ip-mcp": {
      "type": "streamable-http",
      "url": "https://hgreene624--uspto-epo-patent-ip-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_TOKEN>" }
    }
  }
}
```

Or through the Apify MCP gateway: `https://mcp.apify.com?tools=hgreene624/uspto-epo-patent-ip-mcp`.

## Example prompts

- "List the independent claims of `EP3000000` and its DOCDB family members with legal status."
- "Search patents assigned to `Moderna` with CPC `A61K` published since 2024."
- "Has `US10000000` appeared in any federal patent litigation docket?"
- "Show USPTO Federal Register notices about fee changes from the last 30 days."

## Batch use (no MCP)

Pass a list of patent numbers through the [Apify API](https://docs.apify.com/api/v2) or a scheduled run in [Apify Console](https://console.apify.com) for portfolio or litigation watch; export JSON or CSV.

## Honest limits

- Structured claim trees are available for EP and WO publications (EPO OPS). US claim text is not parsed into trees.
- Litigation matching covers US federal dockets on CourtListener only; no PTAB trial documents or non-US courts.
- This is research tooling, not legal advice or a freedom-to-operate opinion.

[All servers](../mcp/) · [llms.txt](../llms.txt)
