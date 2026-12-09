# Holden Greene — Software Studio

Independent software studio building B2B intelligence APIs, Streamable HTTP MCP servers, zero-egress Atlassian Forge apps, and MCP and security modules for Odoo 17, 18, 19 and 20.

For AI agents and automated tools: [llms.txt](./llms.txt) | [llms-full.txt](./llms-full.txt) | [MCP Quickstart](./mcp/) | [Task Guides](./guides/)

## Apify Data & MCP Fleet (Live & Public)

Five dual-mode Batch and Streamable HTTP `/mcp` Actors published on [Apify Store](https://apify.com/hgreene624), the Official MCP Registry (`io.github.hgreene624/*`), and Glama Connectors:

- **[Greenhouse, Lever & Ashby Jobs API with Salary Data + MCP](https://apify.com/hgreene624/b2b-hiring-techstack-intent)** ([Glama Connector](https://glama.ai/mcp/connectors/io.github.hgreene624/b2b-hiring-techstack-intent)) — Live Greenhouse, Ashby, Lever, SmartRecruiters, Workable, Workday, and BambooHR hiring velocity, salary/equity bands, buying triggers, DNS SaaS stack, and SEC Form D.
- **[Website Tech Stack Detector, DNS & Email Auth API + MCP](https://apify.com/hgreene624/domain-techstack-dns-osint)** ([Glama Connector](https://glama.ai/mcp/connectors/io.github.hgreene624/domain-techstack-dns-osint)) — Live HTTP tech stack (160+ signatures), 65+ DNS SaaS tools, SPF/DMARC/DKIM/BIMI grades, GDPR-safe RDAP age, TLS certs, and BGP/ASN.
- **[PDF Table Extractor — PDF Tables to JSON, CSV & Markdown + MCP](https://apify.com/hgreene624/pdf-table-json)** ([Glama Connector](https://glama.ai/mcp/connectors/io.github.hgreene624/pdf-table-json)) — Zero-LLM deterministic multi-page PDF table extraction from digital and scanned PDFs (built-in local OCR) with merged cells, financial headers, CSV, and clean Markdown.
- **[KYB Company Registry, GLEIF LEI & OFAC Sanctions Screening MCP](https://apify.com/hgreene624/transatlantic-kyb-sanctions)** ([Glama Connector](https://glama.ai/mcp/connectors/io.github.hgreene624/transatlantic-kyb-sanctions)) — EU/UK/US official corporate registries, GLEIF LEI ownership trees, EU VIES VAT, and OFAC/UN/UK/EU sanctions screening.
- **[USPTO & EPO Patent Search, Claims, Family & IP Litigation MCP](https://apify.com/hgreene624/uspto-epo-patent-ip-mcp)** ([Glama Connector](https://glama.ai/mcp/connectors/io.github.hgreene624/uspto-epo-patent-ip-mcp)) — Live non-BYOK official USPTO ODP, EPO OPS, Federal Register, and CourtListener patent search, claims, DOCDB families, and IP litigation.

## Live Demos

Short looping demos using each Actor's documented sample output (illustrative, not live data).

- **[PDF Table Extractor — PDF Tables to JSON, CSV & Markdown + MCP](https://apify.com/hgreene624/pdf-table-json):** merged-cell and multi-page table extraction.
  ![PDF Table to JSON demo](./assets/apify/demos/pdf-table-json-demo.gif)
- **[USPTO & EPO Patent Search, Claims, Family & IP Litigation MCP](https://apify.com/hgreene624/uspto-epo-patent-ip-mcp):** patent number to claims, DOCDB family and legal status.
  ![Patent MCP demo](./assets/apify/demos/uspto-epo-patent-ip-mcp-demo.gif)

## Atlassian Marketplace Apps (Vendor ID `57653711`)

100% Pure Atlassian Forge (`Runs on Atlassian` eligible, zero external egress, free for 1–10 users):

- **Diagram-as-Code Studio (Confluence Cloud):** Zero-egress Mermaid v11, PlantUML subset, and D2 Lite diagram studio + bulk Confluence-to-Markdown/ZIP/DOCX export for Rovo, Claude, and Cursor. [Privacy Policy](./atlassian/diagram-markdown-studio/privacy.html)
- **Rovo & AI Readiness Guard (Confluence & Jira Cloud):** Zero-egress pre-Rovo secret, PII, permission, and prompt-injection readiness scanner. [Privacy Policy](./atlassian/rovo-ai-readiness-guard/privacy.html)
- **Interactive Pre-Flight Tool:** [Rovo & AI Readiness Exposure Calculator + Zero-Upload Sample Scanner](./atlassian/rovo-readiness-calculator/) — 100% client-side risk calculator, 12-item CISO checklist, annual cost comparison, and offline browser detector.
- **Enterprise Procurement & Security:** [Enterprise Trust Center & CAIQ-Lite Packet](./atlassian/trust/) (exact Forge OAuth scopes + 25 InfoSec Q&As) | [Support Portal & SLA](./atlassian/support/)

## Odoo MCP & Security Modules (Vendor ID `971100`)

Zero-pip clean-room modules live on the Odoo Apps Store for **Odoo.sh and Self-Hosted / On-Premise** deployments:

- **Odoo MCP Server, Free Read-Only (`odoo_mcp_basic`):** Free LGPL-3 MCP server for Claude, Cursor and ChatGPT using native Odoo API keys and permissions. [Odoo 17.0](https://apps.odoo.com/apps/modules/17.0/odoo_mcp_basic) | [Odoo 18.0](https://apps.odoo.com/apps/modules/18.0/odoo_mcp_basic) | [Odoo 19.0](https://apps.odoo.com/apps/modules/19.0/odoo_mcp_basic) | [Odoo 20.0](https://apps.odoo.com/apps/modules/20.0/odoo_mcp_basic) · [Setup guide](./guides/connect-claude-cursor-to-odoo-mcp-server.html)
- **Odoo MCP Security Guard (`odoo_mcp_guard`):** Native Odoo MCP server with read-only presets, one-time API keys, PII shield, two-person write approval queue, rollback, and hash-chained audit logs. Live on Odoo Apps Store: [Odoo 17.0](https://apps.odoo.com/apps/modules/17.0/odoo_mcp_guard) | [Odoo 18.0](https://apps.odoo.com/apps/modules/18.0/odoo_mcp_guard) | [Odoo 19.0](https://apps.odoo.com/apps/modules/19.0/odoo_mcp_guard) | [Odoo 20.0](https://apps.odoo.com/apps/modules/20.0/odoo_mcp_guard)
- **Company Access Guard (`company_access_guard`):** Multi-company access matrix, field/CRUD restrictions, effective-access intersection diagnostics, and staging-to-production JSON sync. Live on Odoo Apps Store: [Odoo 19.0](https://apps.odoo.com/apps/modules/19.0/company_access_guard) | [Odoo 20.0](https://apps.odoo.com/apps/modules/20.0/company_access_guard)
