# How to Enrich B2B Domain Tech Stack, MX/SPF/DMARC & RDAP Age into Clay in <3s ($2.00/1k)

> **Actor:** `finnvy/b2b-domain-techstack-company-enricher` | **Rate:** **$2.00 / 1,000 domains** (Pay-Per-Event + minimal 512 MB Single-Tenant compute) | **n8n Node:** `n8n-nodes-finnvy@0.2.4`

## Latency & Cost Benchmark

| Approach | Typical Latency | Monthly Cost (10k items) | Browser / Proxy Overhead |
|:--|:--|--:|:--|
| **FINNVY Pure-HTTP (`finnvy/b2b-domain-techstack-company-enricher`)** | **1,850 ms (Pure-HTTP 512 MB) vs 18,000–45,000 ms (Playwright/BuiltWith)** | **Pay-Per-Event ($2.00 / 1,000 domains + minimal compute)** | **Zero (512 MB RAM)** |
| Headless Playwright / Legacy SaaS | 15,000–90,000 ms | $99–$500/mo fixed | High (2–4 GB RAM + residential proxies) |

## Real JSON Output Sample

```json
{
  "domain": "stripe.com",
  "httpStatus": 200,
  "mailProvider": "Google Workspace",
  "spfValid": true,
  "techStack": ["Cloudflare", "React", "Segment"],
  "rdapCreatedDate": "1995-09-12",
  "domainAgeYears": 31.3
}
```

## Connect via Remote MCP or n8n (`v0.2.4`)

- **MCP Endpoint:** `https://mcp.apify.com?tools=finnvy/b2b-domain-techstack-company-enricher`
- **Sync REST API with Budget Brake:** `POST https://api.apify.com/v2/acts/finnvy~b2b-domain-techstack-company-enricher/run-sync-get-dataset-items?format=json&clean=true&maxTotalChargeUsd=1.00`
- **n8n Community Node:** Install `n8n-nodes-finnvy@0.2.4` (`https://www.npmjs.com/package/n8n-nodes-finnvy`, self-hosted) or `@apify/n8n-nodes-apify` (n8n Cloud)

## Get Started

- **Run on Apify Store ($5/mo free credit):** https://apify.com/finnvy
- **Clone Live Clay BYOK Table:** https://app.clay.com/shared-table/share_0tq50yj6fQVgG8AD9Gm
- **n8n Community Node (Self-Hosted):** https://www.npmjs.com/package/n8n-nodes-finnvy
