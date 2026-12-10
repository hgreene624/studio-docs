---
title: "Extract tables from a PDF (digital or scanned) to JSON, CSV or Markdown from an AI agent (MCP)"
description: "Deterministic, zero-LLM PDF table extraction with merged cells, multi-page stitching and built-in local OCR for scanned pages. $0.010 per MCP call + $0.001 per digital page."
---

# Extract tables from a PDF to JSON, CSV or Markdown from an AI agent

**Questions this answers:** "Pull the tables out of this PDF as JSON", "Turn this 10-K schedule into a CSV I can load into Sheets", "This invoice is a scan, can you still read the line items?", "Give me this report as Markdown sections for RAG" — from Claude, Cursor, n8n or any MCP client.

Server: [PDF Table Extractor — PDF Tables to JSON, CSV & Markdown + MCP](https://apify.com/hgreene624/pdf-table-json) · [Glama connector](https://glama.ai/mcp/connectors/io.github.hgreene624/pdf-table-json)

## Tools and what each costs

| Tool | Use it for | Price |
|---|---|---|
| `inspect_pdf_metadata` | Preflight: page count, encrypted or not, scanned-page ratio, outline/bookmarks and an estimated extraction cost, without parsing tables | $0.005 flat |
| `extract_pdf_tables` | Tables only: headers, rows, key-value records, merged-cell spans, confidence score, optional CSV per table | $0.010 per call + $0.001 per digital page + $0.005 per scanned page that OCR actually reads |
| `extract_pdf_document` | Tables plus reading-order Markdown and heading-grouped RAG sections with page numbers | Same as `extract_pdf_tables` |

Scanned pages cost $0 when you pass `ocr_mode: "off"` or when OCR fails. A 16-page digital PDF costs about $0.026 in one MCP call.

## Connect

```json
{
  "mcpServers": {
    "pdf-table-json": {
      "type": "streamable-http",
      "url": "https://hgreene624--pdf-table-json.apify.actor/mcp",
      "headers": { "Authorization": "Bearer <YOUR_APIFY_TOKEN>" }
    }
  }
}
```

Or through the Apify MCP gateway: `https://mcp.apify.com?tools=hgreene624/pdf-table-json`. For stdio-only clients, the [npx launcher](https://github.com/hgreene624/apify-mcp-launcher) runs `npx -y github:hgreene624/apify-mcp-launcher pdf-table-json`.

## Useful arguments

- `url` or `base64_pdf` (private files never need to be public). `pdf_password` unlocks encrypted PDFs and is never logged.
- `page_range` such as `"2-5"` to pay only for the pages you need.
- `table_strategy`: `auto`, `lattice` (ruled tables) or `stream` / `hybrid` (borderless financial tables).
- `stitch_multipage_tables` joins a table that continues across pages and drops repeated headers.
- `include_csv` returns formula-safe CSV per table; `parse_numbers` turns `(1,234)` into `-1234`.
- `ocr_mode`: `auto` (default, OCR only image-only pages), `force` (OCR every page) or `off` (skip scanned pages at $0).

## Example prompts

- "Inspect `https://example.com/annual-report.pdf` first, then extract the tables on pages 40-44 as CSV."
- "Extract the line items from this scanned invoice as JSON records with numbers parsed."
- "Convert this policy PDF to Markdown sections with page numbers so I can index it for RAG."

## Batch use (no MCP)

Run the Actor in [Apify Console](https://console.apify.com) or through the [Apify API](https://docs.apify.com/api/v2) with a list of `urls` (up to 250 PDFs per run on paid plans). The batch start fee is charged once per run, so 100 one-page invoices cost about $0.61 in one batch versus about $1.10 as 100 MCP calls. Results export as JSON, CSV or Excel.

## Honest limits

- One MCP call handles up to 25 pages, 10 MB and about 40 seconds. Use `page_range` or batch mode for longer documents.
- Free Apify accounts get a preview: 5 MCP calls per 24 hours, and 5 PDFs / 25 pages per batch run.
- Extraction is geometric, not a vision model. It will not invent missing values, but it can split or merge columns on unusual layouts; check the per-table `confidence` score.
- OCR is local RapidOCR on CPU. It reads clean scans well; low-resolution, skewed or handwritten pages give weak results.
- The first call after the server has been idle can take noticeably longer while the container starts.

[All task guides](./) · [All servers](../mcp/) · [llms.txt](../llms.txt)
