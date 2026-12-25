# FINNVY MCP, Clay & n8n Agent Skills (`finnvy-mcp-agent-skills`)

Production-ready **MCP Remote Tool Bundles**, **Copy-Paste Clay HTTP API / Webhook Recipes**, **Technical Use-Case Guides**, and **n8n Automation Playbooks** for the 10 Public Set A **FINNVY B2B & AI Data Actors** on Apify Store (`https://apify.com/finnvy`).

> **Zero-Browser Pure-HTTP (256–512 MB RAM, 2–10s latency):** All 10 Actors use transparent Pay-Per-Event pricing (`$0.60–$4.50 / 1,000 items`, with 10%–30% volume tier discounts), unlock `webhookUrl` + `deltaNamespace` + `onlyNewOrChanged` on the Apify Free Plan, and expose Single-Tenant Standby Native MCP (`/mcp`) on `#02, #06, #08, #09`.

---

## 1. Quick-Start Technical Resources

- **Apify Storefront ($5 Free Monthly Credit):** https://apify.com/finnvy
- **Clone Live Clay BYOK Table Template (`b2b-domain-techstack-company-enricher` 25-Domain Sample):** **[Clone Live Clay Table Template ->](https://app.clay.com/shared-table/share_0tq50yj6fQVgG8AD9Gm)**
- **n8n Cloud Integration:** Use the official verified **`@apify/n8n-nodes-apify`** node (**Run Actor** → any `finnvy/*` Actor ID)
- **n8n Self-Hosted Community Node (`v0.2.4` — All 10 Set A Actors):** https://www.npmjs.com/package/n8n-nodes-finnvy · https://github.com/finnvy-ai/n8n-nodes-finnvy
- **Apify Remote MCP Endpoint:** `https://mcp.apify.com`

---

## 2. The 10 Public Set A Actors & Remote MCP Suites (`$0.60–$4.50 / 1k` PPE)

> **Billing Transparency:** The 6 batch Actors (`#01, #03, #04, #05, #07, #10`) include platform compute in the event rate (All-Inclusive PPE). The 4 Single-Tenant Standby MCP Actors (`#02, #06, #08, #09`) run inside your own Apify account for data isolation, so Apify bills minimal 512 MB Pure-HTTP compute (`<0.002 CU`/run) alongside the ultra-low event rate.

| # | Actor | Category | PPE Price (`/1k`, Free → Gold+) | Mode / Standby MCP | Clay Recipe |
|:-:|:--|:--|--:|:--:|:--|
| **#01** | `finnvy/us-global-regulatory-filings-licenses-api` | SEC EDGAR / FDA / NPI-2 | **`$4.00`** (`$2.80`) | Batch (All-Inclusive PPE, 256 MB) | [05 Recipe](clay-recipes/05_us-global-regulatory-filings-licenses-api.md) |
| **#02** | `finnvy/b2b-domain-techstack-company-enricher` | Domain, MX & Tech Stack | **`$2.00`** (`$1.40`) | Single-Tenant Standby `/mcp` (512 MB) | [08 Recipe](clay-recipes/08_b2b-domain-techstack-company-enricher.md) |
| **#03** | `finnvy/apac-b2b-hiring-techstack-signals` | Global Hiring & Tech Stack | **`$2.25`** (`$1.575`) | Batch (All-Inclusive PPE, 256 MB) | [04 Recipe](clay-recipes/04_apac-b2b-hiring-techstack-signals.md) |
| **#04** | `finnvy/b2b-exhibitor-registry-scraper` | Trade Shows & GLEIF | **`$4.00`** (`$2.80`) | Batch (All-Inclusive PPE, 256 MB) | [01 Recipe](clay-recipes/01_b2b-exhibitor-registry-scraper.md) |
| **#05** | `finnvy/global-procurement-tenders-monitor` | EU TED / UK FTS / WB | **`$4.50`** (`$3.15`) | Batch (All-Inclusive PPE, 256 MB) | [03 Recipe](clay-recipes/03_global-procurement-tenders-monitor.md) |
| **#06** | `finnvy/google-news-brand-sentiment-monitor` | News & HN Sentiment | **`$0.85`** (`$0.595`) | Single-Tenant Standby `/mcp` (512 MB) | [09 Recipe](clay-recipes/09_google-news-brand-sentiment-monitor.md) |
| **#07** | `finnvy/shopify-store-catalog-price-monitor` | Shopify Price & Stock | **`$1.20`** (`$0.84`) | Batch (All-Inclusive PPE, 256 MB) | [06 Recipe](clay-recipes/06_shopify-store-catalog-price-monitor.md) |
| **#08** | `finnvy/website-sitemap-rag-markdown-crawler` | `llms.txt` & RAG Markdown | **`$0.60`** (`$0.42`) | Single-Tenant Standby `/mcp` (512 MB) | [10 Recipe](clay-recipes/10_website-sitemap-rag-markdown-crawler.md) |
| **#09** | `finnvy/invoice-table-markdown-mcp` | PDF/DOCX/XLSX Tables | **`$2.50`** (`$1.75`) | Single-Tenant Standby `/mcp` (512 MB) | [02 Recipe](clay-recipes/02_invoice-table-markdown-mcp.md) |
| **#10** | `finnvy/appstore-reviews-sentiment-pain-api` | iOS App Store Churn Pain | **`$0.70`** (`$0.49`) | Batch (All-Inclusive PPE, 256 MB) | [07 Recipe](clay-recipes/07_appstore-reviews-sentiment-pain-api.md) |

### 4 Pre-Bundled Remote MCP URLs (`mcp.apify.com`)

1. **Outbound B2B GTM & Clay Suite (`#02 + #03 + #04`):**  
   `https://mcp.apify.com?tools=finnvy/b2b-exhibitor-registry-scraper,finnvy/apac-b2b-hiring-techstack-signals,finnvy/b2b-domain-techstack-company-enricher`
2. **AI RAG & Document Parsing Suite (`#08 + #09`):**  
   `https://mcp.apify.com?tools=finnvy/invoice-table-markdown-mcp,finnvy/website-sitemap-rag-markdown-crawler`
3. **B2B Market & Regulatory Radar Suite (`#01 + #05 + #06`):**  
   `https://mcp.apify.com?tools=finnvy/us-global-regulatory-filings-licenses-api,finnvy/global-procurement-tenders-monitor,finnvy/google-news-brand-sentiment-monitor`
4. **E-Commerce & SaaS Competitive Suite (`#06 + #07 + #10`):**  
   `https://mcp.apify.com?tools=finnvy/google-news-brand-sentiment-monitor,finnvy/shopify-store-catalog-price-monitor,finnvy/appstore-reviews-sentiment-pain-api`

---

## 3. Technical Use-Case Guides & Clay Playbooks

- [01 — How to Enrich B2B Tech Stack, MX/SPF & RDAP into Clay in <3s ($2.00/1k)](use-case-guides/01_clay_b2b_domain_techstack_spf_rdap.md)
- [02 — How to Convert Docs & llms.txt to RAG Markdown for Vector DBs at $0.60/1k](use-case-guides/02_llms_txt_sitemap_to_rag_markdown.md)
- [03 — How to Monitor EU TED, UK Find a Tender & World Bank RFPs Daily ($4.50/1k)](use-case-guides/03_global_gov_tenders_eu_ted_uk_wb.md)
- [04 — How to Track SEC EDGAR Form D, OpenFDA 510(k) & NPI-2 Filings ($4.00/1k)](use-case-guides/04_sec_edgar_fda_npi2_regulatory_feed.md)
- [05 — How to Parse PDF & XLSX Invoice Tables into Clean JSON/Markdown via MCP ($2.50/1k)](use-case-guides/05_pdf_invoice_tables_to_markdown_mcp.md)
- [06 — How to Mine App Store 1-Star Churn Pain & Shopify Price Drops ($0.70–$1.20/1k)](use-case-guides/06_appstore_churn_and_shopify_price_deltas.md)
- **Multi-Signal Clay Stacks:** [11_multi_signal_clay_stacks.md](clay-recipes/11_multi_signal_clay_stacks.md)
- **All 10 Clay HTTP API & Webhook Recipes:** [clay-recipes/README.md](clay-recipes/README.md)

---

## 4. Repository Structure

```text
finnvy-mcp-agent-skills/
├── README.md                  # Portfolio overview, pricing table & Remote MCP suites
├── clay-recipes/              # Copy-paste Clay HTTP API & Webhook recipes (10 Actors + Multi-Signal Stacks)
└── use-case-guides/           # Technical benchmarks, JSON samples & MCP/n8n integration guides
```
