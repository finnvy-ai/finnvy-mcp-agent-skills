# Finnvy MCP, Clay & n8n Agent Skills (`finnvy-mcp-agent-skills`)

Production-ready **MCP Remote Tool Bundles**, **Copy-Paste Clay HTTP API / Webhook Recipes**, and **n8n Automation Templates** for the 10-Actor **Finnvy B2B & AI Data Portfolio** (`apify.com/finnvy`).

> **V5 Full-Feature Fair-Use Mode:** Every Actor unlocks `webhookUrl`, `deltaNamespace`, and `onlyNewOrChanged` delta monitoring on the **Apify Free Plan** (up to `250` items/run, or `50` pages/docs on `#02` and `#10`), plus Standby REST & Native MCP (`/mcp`) on `#02, #08, #09, #10`.

---

## 1. Quick-Start Stack Links (Affiliate / Partner Variables)

Replace the placeholders below with your verified Zone B partner links before publishing externally:

- **Apify Cloud ($5 Free Monthly Credit + Store Volume Discounts):** `https://apify.com?fpr=h9542r` *(e.g. `https://apify.com/finnvy?fpr=<YOUR_AFFILIATE_ID>`)*
- **n8n Cloud / Self-Hosted (PartnerStack 30% Recurring):** `https://n8n.io`
- **Clay GTM Data Tables (BYOK HTTP API Mode):** `https://clay.com?via=3fe2cd`
- **Clone Live Clay Table Template (#08 25-Domain Sample):** **[Clone Live Clay Table Template ->](https://app.clay.com/shared-table/share_0tq50yj6fQVgG8AD9Gm)** *(Zero-Credit BYOK Workbook ready to duplicate in 1 click)*

---

## 2. The 10-Actor Portfolio & Remote MCP Suites

| # | Actor | Category | PPE Price (`/1k`) | Delta Scan | Standby / Native MCP | Clay Recipe |
|:-:|:--|:--|--:|--:|:--:|:--|
| **01** | `finnvy/b2b-exhibitor-registry-scraper` | Trade Shows & GLEIF | `$8.00` | `—` | Batch + Remote MCP | [01 Recipe](clay-recipes/01_b2b-exhibitor-registry-scraper.md) |
| **02** | `finnvy/invoice-table-markdown-mcp` | PDF/XLSX to JSON/MD | `$15.00` *(Pure PPE)* | `—` | `/mcp`, `POST /v1/convert`, `GET /health` | [02 Recipe](clay-recipes/02_invoice-table-markdown-mcp.md) |
| **03** | `finnvy/global-procurement-tenders-monitor` | EU/UK/WB Tenders | `$15.00` | `$0.005` | Batch + Remote MCP | [03 Recipe](clay-recipes/03_global-procurement-tenders-monitor.md) |
| **04** | `finnvy/apac-b2b-hiring-techstack-signals` | Hiring & Tech Stack | `$5.00` | `—` | Batch + Remote MCP | [04 Recipe](clay-recipes/04_apac-b2b-hiring-techstack-signals.md) |
| **05** | `finnvy/us-global-regulatory-filings-licenses-api` | SEC/FDA/NPI-2 | `$15.00` | `$0.005` | Batch + Remote MCP | [05 Recipe](clay-recipes/05_us-global-regulatory-filings-licenses-api.md) |
| **06** | `finnvy/shopify-store-catalog-price-monitor` | Shopify Price/Restock | `$3.50` | `$0.002` | Batch + Remote MCP | [06 Recipe](clay-recipes/06_shopify-store-catalog-price-monitor.md) |
| **07** | `finnvy/appstore-reviews-sentiment-pain-api` | App Store Churn Pain | `$4.50` | `—` *(Batch Only)* | Batch + Remote MCP | [07 Recipe](clay-recipes/07_appstore-reviews-sentiment-pain-api.md) |
| **08** | `finnvy/b2b-domain-techstack-company-enricher` | Domain & MX/RDAP | `$5.00` | `—` | `/mcp`, `POST /v1/enrich`, `GET /health` | [08 Recipe](clay-recipes/08_b2b-domain-techstack-company-enricher.md) · [Clone Live Clay Table Template](https://app.clay.com/shared-table/share_0tq50yj6fQVgG8AD9Gm) |
| **09** | `finnvy/google-news-brand-sentiment-monitor` | News & HN Sentiment | `$3.50` | `$0.002` | `/mcp`, `POST /v1/search`, `GET /health` | [09 Recipe](clay-recipes/09_google-news-brand-sentiment-monitor.md) |
| **10** | `finnvy/website-sitemap-rag-markdown-crawler` | llms.txt & RAG Crawl | `$4.50` | `—` | `/mcp`, `POST /v1/extract`, `GET /health` | [10 Recipe](clay-recipes/10_website-sitemap-rag-markdown-crawler.md) |

### 4 Pre-Bundled Remote MCP URLs (`mcp.apify.com`)

1. **Outbound B2B GTM & Clay Suite (`#01 + #04 + #08`):**  
   `https://mcp.apify.com?tools=finnvy/b2b-exhibitor-registry-scraper,finnvy/apac-b2b-hiring-techstack-signals,finnvy/b2b-domain-techstack-company-enricher`
2. **AI RAG & Document Parsing Suite (`#02 + #10`):**  
   `https://mcp.apify.com?tools=finnvy/invoice-table-markdown-mcp,finnvy/website-sitemap-rag-markdown-crawler`
3. **B2B Market & Regulatory Radar Suite (`#03 + #05 + #09`):**  
   `https://mcp.apify.com?tools=finnvy/global-procurement-tenders-monitor,finnvy/us-global-regulatory-filings-licenses-api,finnvy/google-news-brand-sentiment-monitor`
4. **E-Commerce & SaaS Competitive Suite (`#06 + #07 + #09`):**  
   `https://mcp.apify.com?tools=finnvy/shopify-store-catalog-price-monitor,finnvy/appstore-reviews-sentiment-pain-api,finnvy/google-news-brand-sentiment-monitor`

---

## 3. Productized Data Feed Packages (Turnkey Managed Feeds — Zero Custom Coding)

Designed for RevOps teams, outbound agencies, and competitive-intelligence leads who want ready-to-consume Clay tables or Slack/HubSpot feeds provisioned via isolated `deltaNamespace` schedules—no bespoke scraping code or engineering bottlenecks.

| Package | Monthly Price | Included Scope | Delivery & Setup | Order / Brief |
| :--- | :---: | :--- | :--- | :---: |
| **Tier 1: Single-Signal Clay Feed** | **`$750 / mo`** | **1 signal pipeline** of your choice (`#01`–`#10`) running on a **daily or weekly** schedule | Provisioned with dedicated `deltaNamespace`, `onlyNewOrChanged: true`, and direct push to your Clay table or Slack channel | [Request Starter ($750/mo) ->](https://tally.so/r/Dq1k8R) |
| **Tier 2: Multi-Signal GTM Stack** | **`$1,450 / mo`** | **3 coordinated signal pipelines** (e.g., `#01` Exhibitors + `#04` Hiring Signals + `#08` Domain Enricher) | Unified Clay / HubSpot / Slack routing, automated deduplication, and `ai-processing` qualification tags enabled | [Request Growth ($1,450/mo) ->](https://tally.so/r/Dq1k8R) |
| **Tier 3: Enterprise Competitive & Regulatory Radar** | **`$2,400 / mo`** | **5-source Competitive & Compliance Radar** (`#03` Tenders + `#05` SEC/FDA + `#06` Shopify + `#07` App Store + `#09` News) + **Dedicated MCP Setup** | Multi-client `deltaNamespace` isolation, Standby `/mcp` endpoint wiring for Claude/Cursor, and priority schedule monitoring | [Request Enterprise ($2,400/mo) ->](https://tally.so/r/Dq1k8R) |

**[Submit Custom B2B Data Feed & Clay/n8n Pipeline Brief ->](https://tally.so/r/Dq1k8R)** *(Private intake form — specify target domains, cadence, and delivery destination)*

---

## 4. Repository Structure

```text
finnvy-mcp-agent-skills/
├── README.md                  # Portfolio overview, Remote MCP suites & Productized Feed tiers
├── clay-recipes/              # Copy-paste Clay HTTP API & Webhook setup guides (10/10 Actors)
│   ├── README.md
│   └── 01..10_<slug>.md
└── lead-magnet-posts/         # Week-1 7-Day Rising Star Blitz LinkedIn posts (4 posts)
    ├── post_01_clay_domain_enricher_byok.md
    ├── post_02_mcp_rag_llms_txt_crawler.md
    ├── post_03_clay_techstack_drift_webhook.md
    └── post_04_rag_plus_enrichment_bundle.md
```

---

## Official n8n Community Node (Live on npm)

Install **n8n-nodes-finnvy** directly inside self-hosted n8n (Settings -> Community Nodes -> Install):

- **Package:** https://www.npmjs.com/package/n8n-nodes-finnvy
- **Source Repo:** https://github.com/maeploy289-commits/n8n-nodes-finnvy
