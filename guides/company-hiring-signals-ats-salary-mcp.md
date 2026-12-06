---
title: "Get a company's open roles, hiring velocity and salary bands from Greenhouse, Lever, Ashby, Workday and BambooHR in an AI agent (MCP)"
description: "Domain in, structured hiring intent out: live ATS job feeds across 7 platforms, 7/30-day velocity, salary/equity bands, GTM triggers, DNS SaaS stack and SEC Form D, from $0.0025 per job."
---

# Company hiring signals and salary bands from an AI agent

**Questions this answers:** "Is this account hiring, how fast, and in which teams?", "What salary bands do they publish for engineers?", "Which ATS do they use?", "Compare hiring across these competitors." — from Claude, Cursor, n8n or any MCP client. Input is a company domain; no LinkedIn scraping.

Server: [Greenhouse, Lever, Ashby, Workday & BambooHR Jobs API with Salary Data + MCP](https://apify.com/hgreene624/b2b-hiring-techstack-intent) · [Glama connector](https://glama.ai/mcp/connectors/io.github.hgreene624/b2b-hiring-techstack-intent)

## Tools and what each costs

| Tool | Use it for | Price |
|---|---|---|
| `resolve_company_ats` | Domain to its verified Greenhouse, Ashby, Lever (US/EU), SmartRecruiters, Workable, Workday or BambooHR board | $0.0025 if resolved; $0 on miss |
| `get_hiring_intent_signals` | 7d/30d velocity, department and seniority mix, DNS SaaS stack, RDAP age | $0.015 if ATS resolved; $0.003 DNS-only fallback; $0 miss |
| `search_company_jobs` | Filtered live postings across 1-10 domains (title keywords, remote/hybrid, min salary, posted within N days) | $0.0025 per delivered job (max 25) |
| `get_account_360_dossier` | Compensation and equity bands, JD tech keywords, SOC 2 / GTM triggers, DNS SaaS, SEC Form D funding | $0.050 per resolved domain |
| `compare_competitor_hiring` | Side-by-side matrix for 2-5 domains | $0.050 per resolved domain |

## Connect

```json
{
  "mcpServers": {
    "b2b-hiring-techstack-intent": {
      "type": "streamable-http",
      "url": "https://hgreene624--b2b-hiring-techstack-intent.apify.actor/mcp",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_TOKEN>" }
    }
  }
}
```

Or through the Apify MCP gateway: `https://mcp.apify.com?tools=hgreene624/b2b-hiring-techstack-intent`.

## Example prompts

- "Which ATS does `notion.so` use, and how many roles did they post in the last 30 days?"
- "Find remote senior backend roles paying at least $180k at these 5 domains, posted in the last 14 days."
- "Compare hiring mix and median salaries across `linear.app`, `asana.com` and `clickup.com`."

## Batch use (no MCP)

Pass a list of account domains through the [Apify API](https://docs.apify.com/api/v2) or a scheduled run in [Apify Console](https://console.apify.com) to refresh CRM hiring signals weekly; export JSON or CSV.

## Honest limits

- Only companies that publish a public job board on one of the 7 supported ATS platforms resolve; others fall back to DNS-only signals.
- Salary bands come only from postings that publish pay; many non-US postings do not.
- Personal contact details in job descriptions are redacted.

[All servers](../mcp/) · [llms.txt](../llms.txt)
