# 09. Google News, HN & RSS Brand Sentiment Clay Recipe

- **Actor:** `finnvy/google-news-brand-sentiment-monitor`
- **Apify Page:** `https://apify.com/finnvy/google-news-brand-sentiment-monitor` *(Zone B affiliate placeholder: `https://apify.com?fpr=h9542r`)*
- **BYOK Credit Saver:** Calling Apify directly via Clay's **HTTP API** enrichment column uses your own Apify token (`$5/mo` free Apify credit included) and consumes **0 Clay Data Credits** per lookup.

---

## Method 1: Clay HTTP API Enrichment Column (Row-by-Row, 2-Minute Setup)

1. In your Clay table, click **Add Enrichment -> HTTP API**.
2. Set **Method** to `POST`.
3. Set **Endpoint URL** to:
   ```text
   https://api.apify.com/v2/acts/finnvy~google-news-brand-sentiment-monitor/run-sync-get-dataset-items
   ```
4. Under **Headers**, add:
   - `Authorization`: `Bearer {{YOUR_APIFY_TOKEN}}` *(store safely in Clay Credentials / Account Keys)*
   - `Content-Type`: `application/json`
5. Paste into **Body (JSON)**:
```json
{
  "queries": [
    "{{Company_Or_Brand}}"
  ],
  "sources": [
    "google_news",
    "hacker_news"
  ],
  "country": "US",
  "language": "en",
  "timeframe": "7d",
  "maxItems": 10,
  "onlyNewOrChanged": false,
  "enableAiEnrichment": true
}
```
6. Under **Field Paths to Extract** (map clean columns straight into Clay):

| Clay Column Name | JSON Path Expression |
| :--- | :--- |
| `title` | `{{HTTP_API_Response.[0].title}}` |
| `publisher` | `{{HTTP_API_Response.[0].publisher}}` |
| `publishedAt` | `{{HTTP_API_Response.[0].publishedAt}}` |
| `sentiment` | `{{HTTP_API_Response.[0].sentiment}}` |
| `sentimentScore` | `{{HTTP_API_Response.[0].sentimentScore}}` |
| `eventTags` | `{{HTTP_API_Response.[0].eventTags}}` |
| `aiBriefingNote` | `{{HTTP_API_Response.[0].aiBriefingNote}}` |
| `articleUrl` | `{{HTTP_API_Response.[0].articleUrl}}` |

### Option B2 — Real-Time Standby Endpoint (`POST /v1/search`)
For sub-2s row enrichment without spinning up a batch run, call your Actor's Standby Server URL (`GET /health` returns `200 OK` at `$0`):
- **Method & Path:** `POST https://<YOUR_STANDBY_ACTOR_URL>/v1/search`
- **Headers:** `Authorization: Bearer {{YOUR_APIFY_TOKEN}}`, `Content-Type: application/json`
- **Field Path Mapping Note:** Standby responses return `{"items": [...], "chargedCount": ...}`, so map fields in Clay via `{{HTTP_API_Response.items.[0].title}}` (instead of `[0].title`).
- **JSON Body:**
```json
{
  "queries": [
    "{{Company_Or_Brand}}"
  ],
  "sources": [
    "google_news",
    "hacker_news"
  ],
  "maxItems": 5,
  "enableAiEnrichment": true
}
```

---

## Method 2: Zero-Middleware Push via Clay Webhook (`webhookUrl`)

1. In Clay, create a **New Table -> Import -> Webhook** and copy the Clay Webhook URL.
2. Run `finnvy/google-news-brand-sentiment-monitor` on an Apify Schedule with `"onlyNewOrChanged": true`, a unique `"deltaNamespace"`, and `"webhookUrl": "<YOUR_CLAY_WEBHOOK_URL>"`.
3. Every newly detected record is pushed automatically as **1 clean JSON row per POST** at **`$0` extra webhook charge** (unlocked on Free & Paid plans).

---

## Method 3: Save Credits with BYOK + Caching Rules

- **Enable Conditional Run Formula in Clay:** Set the HTTP API column's *Only run if* formula so empty URLs/domains are skipped before making a request.
- **Deduplicate Inputs Before Sending:** Apify PPE only charges for valid records saved (`$0` on unreachable domains/URLs).
- **Use `onlyNewOrChanged: true` for Recurring Schedules:** Avoid re-paying for unchanged items across daily or weekly syncs.
