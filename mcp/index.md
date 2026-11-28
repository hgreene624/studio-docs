# Live MCP Servers — Quickstart & Comparison (`hgreene624`)

Five production Streamable HTTP Model Context Protocol (`/mcp`) servers running on Apify with `LIMITED_PERMISSIONS`, Pay-Per-Event pricing, tier volume discounts, and `$0` charged on invalid inputs or unresolved misses. All five are published in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.hgreene624).

## Server Catalog

| Server | Primary Use Case | Base Price | Store Page | Direct MCP Endpoint |
|---|---|---:|---|---|
| **B2B Hiring Intent & ATS Comp** | Live Greenhouse, Ashby, Lever, SmartRecruiters, Workable velocity, salaries, buying triggers, DNS SaaS & SEC Form D | $0.015 / co | [Apify Store](https://apify.com/hgreene624/b2b-hiring-techstack-intent) | `https://hgreene624--b2b-hiring-techstack-intent.apify.actor/mcp` |
| **Domain Tech-Stack & DNS OSINT** | 160+ live web tech signatures, 90+ DNS SaaS tools, SPF/DMARC grade, RDAP age, TLS & BGP/ASN | $0.006 / domain | [Apify Store](https://apify.com/hgreene624/domain-techstack-dns-osint) | `https://hgreene624--domain-techstack-dns-osint.apify.actor/mcp` |
| **PDF Table & Document to JSON** | Zero-LLM deterministic multi-page PDF table extraction with merged cells & Markdown | $0.005 + $0.001/pg | [Apify Store](https://apify.com/hgreene624/pdf-table-json) | `https://hgreene624--pdf-table-json.apify.actor/mcp` |
| **Transatlantic KYB & Sanctions** | EU/UK/US company registries, GLEIF LEI ownership trees, EU VIES VAT & OFAC/UN/UK/EU sanctions | $0.015 / lookup | [Apify Store](https://apify.com/hgreene624/transatlantic-kyb-sanctions) | `https://hgreene624--transatlantic-kyb-sanctions.apify.actor/mcp` |
| **USPTO & EPO Patent / IP Intel** | Official USPTO ODP, EPO OPS & CourtListener patent claims, DOCDB families & IP litigation | $0.005 / lookup | [Apify Store](https://apify.com/hgreene624/uspto-epo-patent-ip-mcp) | `https://hgreene624--uspto-epo-patent-ip-mcp.apify.actor/mcp` |

## Connect in 30 Seconds (Cursor, Claude Code, Windsurf)

Add any server to your MCP JSON configuration using your Apify API token:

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

Or connect via the hosted Apify MCP Gateway: `https://mcp.apify.com?tools=hgreene624/b2b-hiring-techstack-intent`.

## Machine-Readable Indexes for AI Agents

- [llms.txt](https://hgreene624.github.io/studio-docs/llms.txt)
- [llms-full.txt](https://hgreene624.github.io/studio-docs/llms-full.txt)
- [Support & Bug Reports](https://github.com/hgreene624/studio-docs/issues)
