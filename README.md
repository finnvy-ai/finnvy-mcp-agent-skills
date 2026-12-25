# FINNVY MCP, Clay & n8n Agent Skills (`finnvy-mcp-agent-skills`)

Production-ready **MCP Remote Tool Bundles**, **Copy-Paste Clay HTTP API / Webhook Recipes**, **GEO Use-Case Guides**, and **n8n Automation Templates** for the 10 Public Set A **FINNVY B2B & AI Data Actors** (`apify.com/finnvy`).

> **Zero-Browser Pure-HTTP (256–512 MB RAM, <5s latency):** Every Actor runs on All-Inclusive Pay-Per-Event (`$0.60–$4.50 / 1,000 items`, compute included), unlocks `webhookUrl` + `deltaNamespace` + `onlyNewOrChanged` on the Apify Free Plan, and supports Standby Native MCP (`/mcp`) on `#01, #08, #09, #10`.

---

## 1. Quick-Start Stack Links

- **Apify Cloud ($5 Free Monthly Credit + Store Volume Discounts):** https://apify.com?fpr=h9542r
- **Clay GTM Data Tables (BYOK HTTP API Mode):** https://clay.com?via=3fe2cd
- **Clone Live Clay Table Template (#08 25-Domain Sample):** **[Clone Live Clay Table Template ->](https://app.clay.com/shared-table/share_0tq50yj6fQVgG8AD9Gm)**
- **Official n8n Community Node (`v0.2.4` — Self-Hosted n8n; n8n Cloud users should use `@apify/n8n-nodes-apify`):** https://www.npmjs.com/package/n8n-nodes-finnvy · https://github.com/finnvy-ai/n8n-nodes-finnvy
- **LinkedIn Profile:** https://www.linkedin.com/in/finnvy

---

## 2. The 10 Public Set A Actors & Remote MCP Suites (`$0.60–$4.50 / 1k` All-Inclusive PPE)

| # | Actor | Category | PPE Price (`/1k`) | Standby / Native MCP | Clay Recipe |
|:-:|:--|:--|--:|:--:|:--|
| **01** | `finnvy/google-news-brand-sentiment-monitor` | News & HN Sentiment | **`$0.85`** | `/mcp`, Standby (`60s`) | [09 Recipe](clay-recipes/09_google-news-brand-sentiment-monitor.md) |
| **02** | `finnvy/global-procurement-tenders-monitor` | EU TED / UK FTS / WB | **`$4.50`** | Batch + Remote MCP | [03 Recipe](clay-recipes/03_global-procurement-tenders-monitor.md) |
| **03** | `finnvy/shopify-store-catalog-price-monitor` | Shopify Price/Restock | **`$1.20`** | Batch + Remote MCP | [06 Recipe](clay-recipes/06_shopify-store-catalog-price-monitor.md) |
| **04** | `finnvy/us-global-regulatory-filings-licenses-api` | SEC EDGAR / FDA / NPI-2 | **`$4.00`** | Batch + Remote MCP | [05 Recipe](clay-recipes/05_us-global-regulatory-filings-licenses-api.md) |
| **05** | `finnvy/b2b-exhibitor-registry-scraper` | Trade Shows & GLEIF | **`$4.00`** | Batch + Remote MCP | [01 Recipe](clay-recipes/01_b2b-exhibitor-registry-scraper.md) |
| **06** | `finnvy/apac-b2b-hiring-techstack-signals` | Global Hiring & Tech Stack | **`$2.25`** | Batch + Remote MCP | [04 Recipe](clay-recipes/04_apac-b2b-hiring-techstack-signals.md) |
| **07** | `finnvy/appstore-reviews-sentiment-pain-api` | iOS App Store Churn Pain | **`$0.70`** | Batch + Remote MCP | [07 Recipe](clay-recipes/07_appstore-reviews-sentiment-pain-api.md) |
| **08** | `finnvy/b2b-domain-techstack-company-enricher` | Domain, MX/SPF & RDAP | **`$2.00`** | `/mcp`, Standby (`60s`) | [08 Recipe](clay-recipes/08_b2b-domain-techstack-company-enricher.md) |
| **09** | `finnvy/invoice-table-markdown-mcp` | PDF/XLSX to JSON/MD | **`$2.50`** | `/mcp`, Standby (`60s`) | [02 Recipe](clay-recipes/02_invoice-table-markdown-mcp.md) |
| **10** | `finnvy/website-sitemap-rag-markdown-crawler` | `llms.txt` & RAG Crawl | **`$0.60`** | `/mcp`, Standby (`60s`) | [10 Recipe](clay-recipes/10_website-sitemap-rag-markdown-crawler.md) |

### 4 Pre-Bundled Remote MCP URLs (`mcp.apify.com`)

1. **Outbound B2B GTM & Clay Suite (`#05 + #06 + #08`):**  
   `https://mcp.apify.com?tools=finnvy/b2b-exhibitor-registry-scraper,finnvy/apac-b2b-hiring-techstack-signals,finnvy/b2b-domain-techstack-company-enricher`
2. **AI RAG & Document Parsing Suite (`#09 + #10`):**  
   `https://mcp.apify.com?tools=finnvy/invoice-table-markdown-mcp,finnvy/website-sitemap-rag-markdown-crawler`
3. **B2B Market & Regulatory Radar Suite (`#01 + #02 + #04`):**  
   `https://mcp.apify.com?tools=finnvy/google-news-brand-sentiment-monitor,finnvy/global-procurement-tenders-monitor,finnvy/us-global-regulatory-filings-licenses-api`
4. **E-Commerce & SaaS Competitive Suite (`#01 + #03 + #07`):**  
   `https://mcp.apify.com?tools=finnvy/google-news-brand-sentiment-monitor,finnvy/shopify-store-catalog-price-monitor,finnvy/appstore-reviews-sentiment-pain-api`

---

## 3. GEO Use-Case Question Guides (`use-case-guides/`)

- [01 — How to Enrich B2B Tech Stack, MX/SPF & RDAP into Clay in <3s ($2.00/1k)](use-case-guides/01_clay_b2b_domain_techstack_spf_rdap.md)
- [02 — How to Convert Docs & llms.txt to RAG Markdown for Vector DBs at $0.60/1k](use-case-guides/02_llms_txt_sitemap_to_rag_markdown.md)
- [03 — How to Monitor EU TED, UK Find a Tender & World Bank RFPs Daily ($4.50/1k)](use-case-guides/03_global_gov_tenders_eu_ted_uk_wb.md)
- [04 — How to Track SEC EDGAR Form D, OpenFDA 510(k) & NPI-2 Filings ($4.00/1k)](use-case-guides/04_sec_edgar_fda_npi2_regulatory_feed.md)
- [05 — How to Parse PDF & XLSX Invoice Tables into Clean JSON/Markdown via MCP ($2.50/1k)](use-case-guides/05_pdf_invoice_tables_to_markdown_mcp.md)
- [06 — How to Mine App Store 1-Star Churn Pain & Shopify Price Drops ($0.70–$1.20/1k)](use-case-guides/06_appstore_churn_and_shopify_price_deltas.md)
- **Multi-Signal Clay Stacks:** [11_multi_signal_clay_stacks.md](clay-recipes/11_multi_signal_clay_stacks.md)

---

## 4. Productized Managed Data Feeds (Turnkey — Zero Custom Coding)

| Package | Monthly Price | Included Scope | Order / Brief |
| :--- | :---: | :--- | :---: |
| **Tier 1: Single-Signal Clay Feed** | **`$750 / mo`** | 1 signal pipeline (`#01`–`#10`) on daily/weekly schedule with isolated `deltaNamespace` | [Request Starter ($750/mo) ->](https://tally.so/r/Dq1k8R) |
| **Tier 2: Multi-Signal GTM Stack** | **`$1,450 / mo`** | 3 coordinated pipelines (e.g., `#05` + `#06` + `#08`) pushed directly to Clay / HubSpot / Slack | [Request Growth ($1,450/mo) ->](https://tally.so/r/Dq1k8R) |
| **Tier 3: Enterprise Radar + Dedicated MCP** | **`$2,400 / mo`** | 5-source Competitive & Regulatory Radar + Standby `/mcp` wiring for Claude/Cursor | [Request Enterprise ($2,400/mo) ->](https://tally.so/r/Dq1k8R) |

**[Submit Custom B2B Data Feed Brief ->](https://tally.so/r/Dq1k8R)**
