# Holden Greene — Software Studio

Independent software studio building B2B intelligence APIs, Streamable HTTP MCP servers, zero-egress Atlassian Forge apps, and enterprise security modules for Odoo 19 and 20.

For AI agents and automated tools: [llms.txt](./llms.txt) | [llms-full.txt](./llms-full.txt) | [MCP Quickstart](./mcp/)

## Apify Data & MCP Fleet (Live & Public)

Five dual-mode Batch and Streamable HTTP `/mcp` Actors published on [Apify Store](https://apify.com/hgreene624) and the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.hgreene624):

- **[B2B Hiring Intent, ATS Compensation & Tech-Stack API + MCP](https://apify.com/hgreene624/b2b-hiring-techstack-intent)** — Live Greenhouse, Ashby, Lever, SmartRecruiters, and Workable hiring velocity, salary/equity bands, buying triggers, DNS SaaS stack, and SEC Form D.
- **[Domain Tech-Stack, DNS SaaS & Email Security OSINT API + MCP](https://apify.com/hgreene624/domain-techstack-dns-osint)** — Live HTTP tech stack (160+ signatures), 90+ DNS SaaS tools, SPF/DMARC/DKIM grades, GDPR-safe RDAP age, TLS certs, and BGP/ASN.
- **[PDF Table & Document to JSON + Markdown API + MCP](https://apify.com/hgreene624/pdf-table-json)** — Zero-LLM deterministic multi-page PDF table extraction with merged cells, financial headers, and clean Markdown.
- **[Transatlantic KYB, LEI Ownership & Sanctions API + MCP](https://apify.com/hgreene624/transatlantic-kyb-sanctions)** — EU/UK/US corporate registries, GLEIF LEI ownership trees, EU VIES VAT, and OFAC/UN/UK/EU sanctions screening.
- **[USPTO & EPO Patent Claims, Family & IP Litigation API + MCP](https://apify.com/hgreene624/uspto-epo-patent-ip-mcp)** — Official USPTO ODP, EPO OPS, Federal Register, and CourtListener patent claims, DOCDB families, and IP litigation.

## Live Demos

Short looping demos using each Actor's documented sample output (illustrative, not live data).

- **[PDF Table & Document to JSON + MCP](https://apify.com/hgreene624/pdf-table-json):** merged-cell and multi-page table extraction.
  ![PDF Table to JSON demo](./assets/apify/demos/pdf-table-json-demo.gif)
- **[USPTO & EPO Patent Claims, Family & IP Litigation MCP](https://apify.com/hgreene624/uspto-epo-patent-ip-mcp):** patent number to claims, DOCDB family and legal status.
  ![Patent MCP demo](./assets/apify/demos/uspto-epo-patent-ip-mcp-demo.gif)

## Atlassian Marketplace Apps (Vendor ID `57653711`)

100% Pure Atlassian Forge (`Runs on Atlassian` eligible, zero external egress, free for 1–10 users):

- **Diagram-as-Code Studio (Confluence Cloud):** Zero-egress Mermaid v11, PlantUML subset, and D2 Lite diagram studio + LLM Markdown/ZIP/DOCX space export. [Privacy Policy](./atlassian/diagram-markdown-studio/privacy.html)
- **Rovo & AI Readiness Guard (Confluence & Jira Cloud):** Zero-egress pre-Rovo secret, PII, permission, and prompt-injection readiness scanner. [Privacy Policy](./atlassian/rovo-ai-readiness-guard/privacy.html)
- **Support & Security:** [Support Portal & SLA](./atlassian/support/)

## Odoo 19 & 20 Enterprise Security Modules (Vendor ID `971100`)

Zero-pip clean-room modules for **Odoo.sh and Self-Hosted / On-Premise** deployments:

- **Odoo MCP Guard (`odoo_mcp_guard`):** Native Odoo 19 and 20 MCP server with read-only presets, one-time API keys, PII shield, two-person write approval queue, rollback, and hash-chained audit logs.
- **Company Access Guard (`company_access_guard`):** Multi-company access matrix, field/CRUD restrictions, effective-access intersection diagnostics, and staging-to-production JSON sync.
