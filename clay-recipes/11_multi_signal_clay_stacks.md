# 11 — Multi-Signal Clay Stacks (Set A Production Playbooks)

Combine 2–3 **FINNVY** Set A Actors inside one Clay workbook using BYOK HTTP API columns (`?maxTotalChargeUsd=1.00`) to score accounts 5x faster than single-signal enrichment.

## Stack A: High-Intent Outbound GTM (`#06 Hiring` + `#08 Domain Tech/MX` + `#01 News`)
1. Pull active engineering/RevOps hiring signals via `finnvy/apac-b2b-hiring-techstack-signals` (**$3.00/1k**).
2. Enrich each company domain with `finnvy/b2b-domain-techstack-company-enricher` (**$3.50/1k**) for MX/SPF, tech stack, and RDAP age.
3. Layer recent trigger news via `finnvy/google-news-brand-sentiment-monitor` (**$2.50/1k**).

## Stack B: Competitive Displacement (`#07 App Store Pain` + `#10 Docs RAG`)
1. Extract 1–2 star churn complaints via `finnvy/appstore-reviews-sentiment-pain-api` (**$2.00/1k**).
2. Crawl competitor documentation via `finnvy/website-sitemap-rag-markdown-crawler` (**$2.00/1k**) to verify missing features before outreach.

## Stack C: Gov & Enterprise Signal Radar (`#02 Gov Tenders` + `#04 SEC/FDA` + `#09 Invoice MCP`)
1. Track EU TED / UK FTS / World Bank RFPs via `finnvy/global-procurement-tenders-monitor` (**$5.00/1k**).
2. Cross-check US federal filings via `finnvy/us-global-regulatory-filings-licenses-api` (**$5.00/1k**).
3. Parse attached PDF spec/invoice tables via `finnvy/invoice-table-markdown-mcp` (**$5.00/1k**).

- **Apify Free Credit ($5/mo):** https://apify.com?fpr=h9542r
- **Clay BYOK Template:** https://app.clay.com/shared-table/share_0tq50yj6fQVgG8AD9Gm
- **Turnkey Multi-Signal Managed Feed ($1,450/mo):** https://tally.so/r/Dq1k8R
