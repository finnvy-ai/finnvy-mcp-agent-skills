# How to Mine App Store 1-Star Churn Pain ($0.70/1k) & Shopify Price Drops ($1.20/1k)

> **Actor:** `finnvy/appstore-reviews-sentiment-pain-api` | **Rate:** **$0.70 / 1,000 reviews · $1.20 / 1,000 SKUs** (All-Inclusive Pay-Per-Event) | **n8n Node:** `n8n-nodes-finnvy@0.2.4`

## Latency & Cost Benchmark

| Approach | Typical Latency | Monthly Cost (10k items) | Browser / Proxy Overhead |
|:--|:--|--:|:--|
| **FINNVY Pure-HTTP (`finnvy/appstore-reviews-sentiment-pain-api`)** | **1,200–2,900 ms JSON RSS/CDN endpoints vs blocked browser scrapers** | **All-Inclusive Pay-Per-Event ($0.70 / 1,000 reviews · $1.20 / 1,000 SKUs)** | **Zero (256 MB RAM)** |
| Headless Playwright / Legacy SaaS | 15,000–90,000 ms | $99–$500/mo fixed | High (2–4 GB RAM + residential proxies) |

## Real JSON Output Sample

```json
{
  "appName": "Notion",
  "country": "us",
  "rating": 1,
  "painCategory": "offline_sync_latency",
  "reviewSnippet": "Pages take too long to load on mobile when switching workspaces."
}
```

## Connect via Remote MCP or n8n (`v0.2.4`)

- **MCP Endpoint:** `https://mcp.apify.com?tools=finnvy/appstore-reviews-sentiment-pain-api,finnvy/shopify-store-catalog-price-monitor`
- **Sync REST API with Budget Brake:** `POST https://api.apify.com/v2/acts/finnvy~appstore-reviews-sentiment-pain-api/run-sync-get-dataset-items?format=json&clean=true&maxTotalChargeUsd=1.00`
- **n8n Community Node:** Install `n8n-nodes-finnvy@0.2.4` (`https://www.npmjs.com/package/n8n-nodes-finnvy`, self-hosted) or `@apify/n8n-nodes-apify` (n8n Cloud)

## Get Started (Free Tier + Managed Option)

- **Start Free on Apify ($5/mo credit):** https://apify.com?fpr=h9542r
- **Clone Live Clay BYOK Table:** https://app.clay.com/shared-table/share_0tq50yj6fQVgG8AD9Gm
- **Need a Turnkey Managed Data Feed ($750–$2,400/mo)?** https://tally.so/r/Dq1k8R
