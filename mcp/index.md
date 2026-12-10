# Live MCP Servers — Quickstart & Comparison (`hgreene624`)

Five production Streamable HTTP Model Context Protocol (`/mcp`) servers running on Apify with `LIMITED_PERMISSIONS`, Pay-Per-Event pricing, tier volume discounts, and `$0` charged on invalid inputs or unresolved misses. All five are published in the Official MCP Registry (`io.github.hgreene624/*`) and verified on Glama Connectors.

## Server Catalog

| Server | Primary Use Case | Base Price | Store & Glama | Direct MCP Endpoint |
|---|---|---:|---|---|
| **Greenhouse, Lever, Ashby, Workday & BambooHR Jobs API + MCP** | Live Greenhouse, Ashby, Lever, SmartRecruiters, Workable, Workday, BambooHR velocity, salaries, buying triggers, DNS SaaS & SEC Form D | $0.015 / co | [Apify Store](https://apify.com/hgreene624/b2b-hiring-techstack-intent) · [Glama](https://glama.ai/mcp/connectors/io.github.hgreene624/b2b-hiring-techstack-intent) | `https://hgreene624--b2b-hiring-techstack-intent.apify.actor/mcp` |
| **Website Tech Stack & DNS OSINT MCP** | 160+ live web tech signatures, 65+ DNS SaaS tools, SPF/DMARC/BIMI grade, RDAP age, TLS & BGP/ASN | $0.006 / domain | [Apify Store](https://apify.com/hgreene624/domain-techstack-dns-osint) · [Glama](https://glama.ai/mcp/connectors/io.github.hgreene624/domain-techstack-dns-osint) | `https://hgreene624--domain-techstack-dns-osint.apify.actor/mcp` |
| **PDF Table Extractor to JSON, CSV & Markdown MCP** | Zero-LLM deterministic multi-page PDF table extraction from digital and scanned PDFs (built-in local OCR) with merged cells, CSV & Markdown | $0.005 + $0.001/pg | [Apify Store](https://apify.com/hgreene624/pdf-table-json) · [Glama](https://glama.ai/mcp/connectors/io.github.hgreene624/pdf-table-json) | `https://hgreene624--pdf-table-json.apify.actor/mcp` |
| **KYB Company Registry, GLEIF LEI & OFAC Sanctions MCP** | EU/UK/US company registries, GLEIF LEI ownership trees, EU VIES VAT & OFAC/UN/UK/EU sanctions | $0.015 / lookup | [Apify Store](https://apify.com/hgreene624/transatlantic-kyb-sanctions) · [Glama](https://glama.ai/mcp/connectors/io.github.hgreene624/transatlantic-kyb-sanctions) | `https://hgreene624--transatlantic-kyb-sanctions.apify.actor/mcp` |
| **USPTO & EPO Patent Search & IP Litigation MCP** | Live non-BYOK USPTO ODP, EPO OPS & CourtListener patent search, claims, DOCDB families & IP litigation | $0.005 / lookup | [Apify Store](https://apify.com/hgreene624/uspto-epo-patent-ip-mcp) · [Glama](https://glama.ai/mcp/connectors/io.github.hgreene624/uspto-epo-patent-ip-mcp) | `https://hgreene624--uspto-epo-patent-ip-mcp.apify.actor/mcp` |

## Glama Connector Quality Badges

Inspect tool definitions and live endpoint health on Glama Connectors:

- [![B2B Hiring Intent MCP connector](https://glama.ai/mcp/connectors/io.github.hgreene624/b2b-hiring-techstack-intent/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.hgreene624/b2b-hiring-techstack-intent) — [Greenhouse, Lever & Ashby Jobs API + MCP](https://glama.ai/mcp/connectors/io.github.hgreene624/b2b-hiring-techstack-intent)
- [![Domain Tech-Stack OSINT MCP connector](https://glama.ai/mcp/connectors/io.github.hgreene624/domain-techstack-dns-osint/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.hgreene624/domain-techstack-dns-osint) — [Website Tech Stack & DNS OSINT MCP](https://glama.ai/mcp/connectors/io.github.hgreene624/domain-techstack-dns-osint)
- [![PDF Table Extractor MCP connector](https://glama.ai/mcp/connectors/io.github.hgreene624/pdf-table-json/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.hgreene624/pdf-table-json) — [PDF Table Extractor to JSON, CSV & Markdown MCP](https://glama.ai/mcp/connectors/io.github.hgreene624/pdf-table-json)
- [![KYB & OFAC Sanctions MCP connector](https://glama.ai/mcp/connectors/io.github.hgreene624/transatlantic-kyb-sanctions/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.hgreene624/transatlantic-kyb-sanctions) — [KYB Company Registry, GLEIF LEI & OFAC Sanctions MCP](https://glama.ai/mcp/connectors/io.github.hgreene624/transatlantic-kyb-sanctions)
- [![USPTO & EPO Patent Search MCP connector](https://glama.ai/mcp/connectors/io.github.hgreene624/uspto-epo-patent-ip-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.hgreene624/uspto-epo-patent-ip-mcp) — [USPTO & EPO Patent Search & IP Litigation MCP](https://glama.ai/mcp/connectors/io.github.hgreene624/uspto-epo-patent-ip-mcp)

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

## Task Guides

- [Screen a company against OFAC/UN/UK/EU sanctions and resolve its GLEIF LEI ownership tree (MCP)](../guides/screen-company-ofac-sanctions-gleif-lei-mcp.html)
- [Detect a website tech stack and audit SPF/DMARC/DKIM/BIMI (MCP)](../guides/website-tech-stack-dmarc-spf-audit-mcp.html)
- [Patent claims, DOCDB family, legal status and US patent litigation for a patent number (MCP)](../guides/patent-claims-family-litigation-mcp.html)
- [Company open roles, hiring velocity and salary bands from Greenhouse, Lever, Ashby, Workday and BambooHR (MCP)](../guides/company-hiring-signals-ats-salary-mcp.html)
- [Connect Claude, Cursor or ChatGPT to Odoo 17, 18, 19 or 20 with an MCP server](../guides/connect-claude-cursor-to-odoo-mcp-server.html)
- [Extract tables from a PDF (digital or scanned) to JSON, CSV or Markdown (MCP)](../guides/extract-pdf-tables-to-json-csv-mcp.html)

## Machine-Readable Indexes for AI Agents

- [llms.txt](https://hgreene624.github.io/studio-docs/llms.txt)
- [llms-full.txt](https://hgreene624.github.io/studio-docs/llms-full.txt)
- [Support & Bug Reports](https://github.com/hgreene624/studio-docs/issues)
