# Live Streamable HTTP MCP Servers & B2B Data APIs (`hgreene624`)

Five production Apify Actors supporting both **Batch API** (CSV, JSON, Excel, Clay, n8n) and **Stateless Streamable HTTP MCP** (`/mcp`) for Claude, Cursor, Windsurf, ChatGPT, and autonomous AI agents.

All five are registered in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.hgreene624) under `io.github.hgreene624/*`, run with `LIMITED_PERMISSIONS`, include volume discounts up to 35%–40% off, and charge **$0 on invalid inputs or unresolved misses**.

## Catalog & Live Pricing

| Server | Best For | Primary Price | Per 1,000 | Live Links |
|---|---|---:|---:|---|
| **B2B Hiring Intent & ATS Comp** | Live Greenhouse, Ashby, Lever, SmartRecruiters, Workable velocity, salaries, buying triggers, DNS SaaS & SEC Form D | $0.015 / company | $15 | [Apify Store](https://apify.com/hgreene624/b2b-hiring-techstack-intent) |
| **Domain Tech-Stack & DNS OSINT** | 160+ live HTTP/HTML tech signatures, 90+ DNS SaaS tools, SPF/DMARC/DKIM grade, RDAP age & TLS cert audit | $0.006 / domain | $6 | [Apify Store](https://apify.com/hgreene624/domain-techstack-dns-osint) |
| **PDF Table & Document to JSON** | Zero-LLM deterministic PDF table extraction preserving merged cells, multi-row headers & multi-page stitching | $0.001 / page | $1 | [Apify Store](https://apify.com/hgreene624/pdf-table-json) |
| **Transatlantic KYB & Sanctions** | Official EU/UK/US registries, GLEIF LEI ownership trees, EU VIES VAT & OFAC/UN/UK/EU sanctions screening | $0.015 / lookup | $15 | [Apify Store](https://apify.com/hgreene624/transatlantic-kyb-sanctions) |
| **USPTO & EPO Patent IP Intel** | Official USPTO ODP, EPO OPS & CourtListener claims, DOCDB families, prosecution & federal IP litigation | $0.005 / lookup | $5 | [Apify Store](https://apify.com/hgreene624/uspto-epo-patent-ip-mcp) |

## Quick Copy-Paste MCP Configuration (Cursor, Claude Code, Windsurf)

```json
{
  "mcpServers": {
    "b2b-hiring-techstack-intent": {
      "type": "streamable-http",
      "url": "https://hgreene624--b2b-hiring-techstack-intent.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### Direct Streamable HTTP MCP Endpoints

- `https://hgreene624--b2b-hiring-techstack-intent.apify.actor/mcp`
- `https://hgreene624--domain-techstack-dns-osint.apify.actor/mcp`
- `https://hgreene624--pdf-table-json.apify.actor/mcp`
- `https://hgreene624--transatlantic-kyb-sanctions.apify.actor/mcp`
- `https://hgreene624--uspto-epo-patent-ip-mcp.apify.actor/mcp`

## Agent-Readable Documentation

- [llms.txt](https://hgreene624.github.io/studio-docs/llms.txt)
- [llms-full.txt](https://hgreene624.github.io/studio-docs/llms-full.txt)
- [Back to Studio Home](https://hgreene624.github.io/studio-docs/)
