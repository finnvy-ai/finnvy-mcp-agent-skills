# How to Parse PDF & XLSX Invoice Line-Item Tables into JSON/Markdown via MCP ($2.50/1k)

> **Actor:** `finnvy/invoice-table-markdown-mcp` | **Rate:** **$2.50 / 1,000 documents** (Pay-Per-Event) | **n8n Node:** `n8n-nodes-finnvy@0.2.4`

## Latency & Cost Benchmark

| Approach | Typical Latency | Monthly Cost (10k items) | Browser / Proxy Overhead |
|:--|:--|--:|:--|
| **FINNVY Pure-HTTP (`finnvy/invoice-table-markdown-mcp`)** | **950–2,800 ms Pure-Python stream parsing vs $0.05–$0.20/page OCR SaaS** | **Pay-Per-Event ($2.50 / 1,000 documents)** | **Zero (512 MB RAM)** |
| Headless Playwright / Legacy SaaS | 15,000–90,000 ms | $99–$500/mo fixed | High (2–4 GB RAM + residential proxies) |

## Real JSON Output Sample

```json
{
  "sourceUrl": "https://example.org/invoice-q4.pdf",
  "pageCount": 2,
  "tableCount": 1,
  "markdownTable": "| Item | Qty | Total |\n|---|---:|---:|\n| Cloud API Tier | 1 | $1,200.00 |"
}
```

## Connect via Remote MCP or n8n (`v0.2.4`)

- **MCP Endpoint:** `https://mcp.apify.com?tools=finnvy/invoice-table-markdown-mcp`
- **Sync REST API with Budget Brake:** `POST https://api.apify.com/v2/acts/finnvy~invoice-table-markdown-mcp/run-sync-get-dataset-items?format=json&clean=true&maxTotalChargeUsd=1.00`
- **n8n Community Node:** Install `n8n-nodes-finnvy@0.2.4` (`https://www.npmjs.com/package/n8n-nodes-finnvy`, self-hosted) or `@apify/n8n-nodes-apify` (n8n Cloud)

## Get Started (Free Tier + Managed Option)

- **Start Free on Apify ($5/mo credit):** https://apify.com?fpr=h9542r
- **Clone Live Clay BYOK Table:** https://app.clay.com/shared-table/share_0tq50yj6fQVgG8AD9Gm
- **Need a Turnkey Managed Data Feed ($750–$2,400/mo)?** https://tally.so/r/Dq1k8R
