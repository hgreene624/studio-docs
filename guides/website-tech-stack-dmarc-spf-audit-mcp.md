---
title: "Detect a website's tech stack and audit SPF, DMARC, DKIM and BIMI from an AI agent (MCP)"
description: "Live website tech stack (160+ signatures), DNS SaaS footprint, email-auth grade, RDAP domain age, TLS expiry and optional BGP/ASN + CT subdomains, $0.003-$0.016 per domain."
---

# Detect a website's tech stack and audit email authentication from an AI agent

**Questions this answers:** "What is this company's website built on and which SaaS vendors do they use?", "Is their SPF/DMARC set up correctly before we send outreach?", "When does their TLS certificate expire?" — from Claude, Cursor, n8n or any MCP client.

Server: [Website Tech Stack Detector, DNS/Email-Auth, RDAP & TLS MCP](https://apify.com/hgreene624/domain-techstack-dns-osint) · [Glama connector](https://glama.ai/mcp/connectors/io.github.hgreene624/domain-techstack-dns-osint)

## Tools and what each costs

| Tool | Use it for | Price |
|---|---|---|
| `audit_email_deliverability_dns` | MX/email provider, SPF, DMARC, BIMI, 9 DKIM selectors, CAA, 65+ SaaS TXT verification records | $0.003; $0 on NXDOMAIN or invalid domain |
| `inspect_domain_techstack` | Everything above + live website tech stack (160+ signatures), HTTP security-header grade, RDAP domain age, TLS certificate | $0.006 (drops to $0.003 if HTTP and TLS both fail) |
| `inspect_domain_deep_osint` | Core profile + BGP/ASN ownership + Certificate Transparency subdomain exposure (vendor TPRM) | $0.006 + $0.010 only when both ASN and CT succeed |
| `batch_compare_domains` | Side-by-side table for 2-10 domains | $0.006 per valid domain |

## Connect

```json
{
  "mcpServers": {
    "domain-techstack-dns-osint": {
      "type": "streamable-http",
      "url": "https://hgreene624--domain-techstack-dns-osint.apify.actor/mcp",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_TOKEN>" }
    }
  }
}
```

Or through the Apify MCP gateway: `https://mcp.apify.com?tools=hgreene624/domain-techstack-dns-osint`.

## Example prompts

- "Audit DMARC, SPF and DKIM for `example.com` and tell me if mail would pass alignment."
- "Compare the tech stacks and email providers of these 5 competitor domains."
- "Run a deep OSINT vendor profile on `vendor.io`: ASN owner, exposed subdomains, TLS expiry."

## Batch use (no MCP)

Pass a list of domains through the [Apify API](https://docs.apify.com/api/v2) or a scheduled run in [Apify Console](https://console.apify.com) for weekly vendor or prospect monitoring; export JSON or CSV.

## Honest limits

- Tech detection is passive (headers, HTML, scripts, DNS). It will miss back-end tools that leave no public trace.
- RDAP registrant contact data is redacted on purpose; you get registrar, creation date and age.
- DKIM is checked against 9 common selectors, not an exhaustive selector search.

[All servers](../mcp/) · [llms.txt](../llms.txt)
