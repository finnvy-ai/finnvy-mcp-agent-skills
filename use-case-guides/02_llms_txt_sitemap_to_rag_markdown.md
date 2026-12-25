# How to Convert Website Docs & llms.txt to Clean RAG Markdown for Vector DBs at $0.60/1k

> **Actor:** `finnvy/website-sitemap-rag-markdown-crawler` | **Rate:** **$0.60 / 1,000 pages** (All-Inclusive Pay-Per-Event) | **n8n Node:** `n8n-nodes-finnvy@0.2.4`

## Latency & Cost Benchmark

| Approach | Typical Latency | Monthly Cost (10k items) | Browser / Proxy Overhead |
|:--|:--|--:|:--|
| **FINNVY Pure-HTTP (`finnvy/website-sitemap-rag-markdown-crawler`)** | **809–2,400 ms (Pure-HTTP + Trafilatura) vs 35,000–90,000 ms (Headless Browser)** | **All-Inclusive Pay-Per-Event ($0.60 / 1,000 pages)** | **Zero (512 MB RAM)** |
| Headless Playwright / Legacy SaaS | 15,000–90,000 ms | $99–$500/mo fixed | High (2–4 GB RAM + residential proxies) |

## Real JSON Output Sample

```json
{
  "url": "https://apify.com/docs",
  "discoveredVia": "llms.txt",
  "chunkIndex": 0,
  "wordCount": 214,
  "markdown": "# Apify Documentation\nRun serverless cloud actors via REST API or MCP..."
}
```

## Connect via Remote MCP or n8n (`v0.2.4`)

- **MCP Endpoint:** `https://mcp.apify.com?tools=finnvy/website-sitemap-rag-markdown-crawler`
- **Sync REST API with Budget Brake:** `POST https://api.apify.com/v2/acts/finnvy~website-sitemap-rag-markdown-crawler/run-sync-get-dataset-items?format=json&clean=true&maxTotalChargeUsd=1.00`
- **n8n Community Node:** Install `n8n-nodes-finnvy@0.2.4` (`https://www.npmjs.com/package/n8n-nodes-finnvy`, self-hosted) or `@apify/n8n-nodes-apify` (n8n Cloud)

## Get Started (Free Tier + Managed Option)

- **Start Free on Apify ($5/mo credit):** https://apify.com?fpr=h9542r
- **Clone Live Clay BYOK Table:** https://app.clay.com/shared-table/share_0tq50yj6fQVgG8AD9Gm
- **Need a Turnkey Managed Data Feed ($750–$2,400/mo)?** https://tally.so/r/Dq1k8R
