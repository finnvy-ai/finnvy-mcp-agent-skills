# Post 2 (Day 3 — Rising Star Blitz #10): Turn Any `llms.txt` or `.xml.gz` Sitemap into Vector-Ready RAG Chunks in <4s

If your AI agent or RAG pipeline still spins up a heavy headless browser just to read `/docs` or `/llms.txt`, you are paying 10x too much in latency and compute.

We built **Fast Website Content Crawler: `llms.txt`, Sitemap & RAG Markdown** (`finnvy/website-sitemap-rag-markdown-crawler`):

1. Auto-discovers `/llms.txt`, `/robots.txt`, and nested `.xml` / `.xml.gz` sitemaps in pure async HTTP (<512 MB RAM)
2. Strips navbars, cookie banners, and boilerplate with Apache-2.0 **Trafilatura**
3. Pre-splits clean Markdown into paragraph-aligned **`ragChunks`** (`chunkMaxChars`) ready for Pinecone, Qdrant, Supabase `pgvector`, or n8n
4. Tracks **SHA-256 `contentHash`** (`onlyNewOrChanged: true`) so your weekly schedule only re-embeds pages that actually changed
5. Native **MCP (`/mcp`)** + Standby `POST /v1/extract` (`$0.60 / 1,000` pages, `$0` on Cloudflare blocks)

Want the **n8n + Claude MCP setup JSON + benchmark Markdown export**?

**Comment `"RAG"` below** and I'll share the GitHub recipe kit (`finnvy-mcp-agent-skills`).
