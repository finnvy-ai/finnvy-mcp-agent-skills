# How to Monitor EU TED, UK Find a Tender & World Bank Government RFPs Daily ($4.50/1k)

> **Actor:** `finnvy/global-procurement-tenders-monitor` | **Rate:** **$4.50 / 1,000 tenders** (All-Inclusive Pay-Per-Event) | **n8n Node:** `n8n-nodes-finnvy@0.2.4`

## Latency & Cost Benchmark

| Approach | Typical Latency | Monthly Cost (10k items) | Browser / Proxy Overhead |
|:--|:--|--:|:--|
| **FINNVY Pure-HTTP (`finnvy/global-procurement-tenders-monitor`)** | **1,400–3,200 ms unified JSON API vs manual portal scraping** | **All-Inclusive Pay-Per-Event ($4.50 / 1,000 tenders)** | **Zero (256 MB RAM)** |
| Headless Playwright / Legacy SaaS | 15,000–90,000 ms | $99–$500/mo fixed | High (2–4 GB RAM + residential proxies) |

## Real JSON Output Sample

```json
{
  "source": "eu_ted",
  "noticeId": "TED-2026-884102",
  "title": "Cloud Data Platform & AI Security Audit Services",
  "countryCode": "DE",
  "cpvCode": "72000000",
  "deadlineDate": "2027-01-18"
}
```

## Connect via Remote MCP or n8n (`v0.2.4`)

- **MCP Endpoint:** `https://mcp.apify.com?tools=finnvy/global-procurement-tenders-monitor`
- **Sync REST API with Budget Brake:** `POST https://api.apify.com/v2/acts/finnvy~global-procurement-tenders-monitor/run-sync-get-dataset-items?format=json&clean=true&maxTotalChargeUsd=1.00`
- **n8n Community Node:** Install `n8n-nodes-finnvy@0.2.4` (`https://www.npmjs.com/package/n8n-nodes-finnvy`, self-hosted) or `@apify/n8n-nodes-apify` (n8n Cloud)

## Get Started (Free Tier + Managed Option)

- **Start Free on Apify ($5/mo credit):** https://apify.com?fpr=h9542r
- **Clone Live Clay BYOK Table:** https://app.clay.com/shared-table/share_0tq50yj6fQVgG8AD9Gm
- **Need a Turnkey Managed Data Feed ($750–$2,400/mo)?** https://tally.so/r/Dq1k8R
