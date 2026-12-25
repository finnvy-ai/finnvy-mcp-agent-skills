# How to Track SEC EDGAR Form D, OpenFDA 510(k) & CMS NPI-2 Filings in One JSON Feed ($4.00/1k)

> **Actor:** `finnvy/us-global-regulatory-filings-licenses-api` | **Rate:** **$4.00 / 1,000 filings** (All-Inclusive Pay-Per-Event) | **n8n Node:** `n8n-nodes-finnvy@0.2.4`

## Latency & Cost Benchmark

| Approach | Typical Latency | Monthly Cost (10k items) | Browser / Proxy Overhead |
|:--|:--|--:|:--|
| **FINNVY Pure-HTTP (`finnvy/us-global-regulatory-filings-licenses-api`)** | **1,114–2,353 ms official federal APIs vs $500+/mo legacy compliance databases** | **All-Inclusive Pay-Per-Event ($4.00 / 1,000 filings)** | **Zero (256 MB RAM)** |
| Headless Playwright / Legacy SaaS | 15,000–90,000 ms | $99–$500/mo fixed | High (2–4 GB RAM + residential proxies) |

## Real JSON Output Sample

```json
{
  "source": "sec_edgar",
  "formType": "D",
  "entityName": "Acme AI Infrastructure Inc.",
  "filedAt": "2026-12-18",
  "offeringAmountUsd": 12500000
}
```

## Connect via Remote MCP or n8n (`v0.2.4`)

- **MCP Endpoint:** `https://mcp.apify.com?tools=finnvy/us-global-regulatory-filings-licenses-api`
- **Sync REST API with Budget Brake:** `POST https://api.apify.com/v2/acts/finnvy~us-global-regulatory-filings-licenses-api/run-sync-get-dataset-items?format=json&clean=true&maxTotalChargeUsd=1.00`
- **n8n Community Node:** Install `n8n-nodes-finnvy@0.2.4` (`https://www.npmjs.com/package/n8n-nodes-finnvy`, self-hosted) or `@apify/n8n-nodes-apify` (n8n Cloud)

## Get Started (Free Tier + Managed Option)

- **Start Free on Apify ($5/mo credit):** https://apify.com?fpr=h9542r
- **Clone Live Clay BYOK Table:** https://app.clay.com/shared-table/share_0tq50yj6fQVgG8AD9Gm
- **Need a Turnkey Managed Data Feed ($750–$2,400/mo)?** https://tally.so/r/Dq1k8R
