# 10. Website llms.txt & Sitemap RAG Markdown Clay Recipe

- **Actor:** `finnvy/website-sitemap-rag-markdown-crawler`
- **Apify Page:** `https://apify.com/finnvy/website-sitemap-rag-markdown-crawler` *(Zone B affiliate placeholder: `https://apify.com?fpr=h9542r`)*
- **BYOK Credit Saver:** Calling Apify directly via Clay's **HTTP API** enrichment column uses your own Apify token (`$5/mo` free Apify credit included) and consumes **0 Clay Data Credits** per lookup.

---

## Method 1: Clay HTTP API Enrichment Column (Row-by-Row, 2-Minute Setup)

1. In your Clay table, click **Add Enrichment -> HTTP API**.
2. Set **Method** to `POST`.
3. Set **Endpoint URL** to:
   ```text
   https://api.apify.com/v2/acts/finnvy~website-sitemap-rag-markdown-crawler/run-sync-get-dataset-items
   ```
4. Under **Headers**, add:
   - `Authorization`: `Bearer {{YOUR_APIFY_TOKEN}}` *(store safely in Clay Credentials / Account Keys)*
   - `Content-Type`: `application/json`
5. Paste into **Body (JSON)**:
```json
{
  "startUrls": [
    {
      "url": "{{Company_Website_URL}}"
    }
  ],
  "discoverViaSitemap": true,
  "chunkMaxChars": 1200,
  "maxPages": 5,
  "onlyNewOrChanged": false,
  "enableAiEnrichment": true
}
```
6. Under **Field Paths to Extract** (map clean columns straight into Clay):

| Clay Column Name | JSON Path Expression |
| :--- | :--- |
| `url` | `{{HTTP_API_Response.[0].url}}` |
| `title` | `{{HTTP_API_Response.[0].title}}` |
| `discoveryMethod` | `{{HTTP_API_Response.[0].discoveryMethod}}` |
| `wordCount` | `{{HTTP_API_Response.[0].wordCount}}` |
| `estimatedTokens` | `{{HTTP_API_Response.[0].estimatedTokens}}` |
| `chunkCount` | `{{HTTP_API_Response.[0].chunkCount}}` |
| `markdown` | `{{HTTP_API_Response.[0].markdown}}` |
| `aiRagQualityNote` | `{{HTTP_API_Response.[0].aiRagQualityNote}}` |

### Option B2 — Real-Time Standby Endpoint (`POST /v1/extract`)
For sub-2s row enrichment without spinning up a batch run, call your Actor's Standby Server URL (`GET /health` returns `200 OK` at `$0`):
- **Method & Path:** `POST https://<YOUR_STANDBY_ACTOR_URL>/v1/extract`
- **Headers:** `Authorization: Bearer {{YOUR_APIFY_TOKEN}}`, `Content-Type: application/json`
- **Field Path Mapping Note:** Standby responses return `{"items": [...], "chargedCount": ...}`, so map fields in Clay via `{{HTTP_API_Response.items.[0].url}}` (instead of `[0].url`).
- **JSON Body:**
```json
{
  "urls": [
    "{{Company_Website_URL}}"
  ],
  "discoverViaSitemap": false,
  "maxPages": 3,
  "enableAiEnrichment": true
}
```

---

## Method 2: Zero-Middleware Push via Clay Webhook (`webhookUrl`)

1. In Clay, create a **New Table -> Import -> Webhook** and copy the Clay Webhook URL.
2. Run `finnvy/website-sitemap-rag-markdown-crawler` on an Apify Schedule with `"onlyNewOrChanged": true`, a unique `"deltaNamespace"`, and `"webhookUrl": "<YOUR_CLAY_WEBHOOK_URL>"`.
3. Every newly detected record is pushed automatically as **1 clean JSON row per POST** at **`$0` extra webhook charge** (unlocked on Free & Paid plans).

---

## Method 3: Save Credits with BYOK + Caching Rules

- **Enable Conditional Run Formula in Clay:** Set the HTTP API column's *Only run if* formula so empty URLs/domains are skipped before making a request.
- **Deduplicate Inputs Before Sending:** Apify PPE only charges for valid records saved (`$0` on unreachable domains/URLs).
- **Use `onlyNewOrChanged: true` for Recurring Schedules:** Avoid re-paying for unchanged items across daily or weekly syncs.
