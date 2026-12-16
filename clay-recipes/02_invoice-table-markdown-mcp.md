# 02. PDF Invoice & Table to JSON Markdown Clay Recipe

- **Actor:** `finnvy/invoice-table-markdown-mcp`
- **Apify Page:** `https://apify.com/finnvy/invoice-table-markdown-mcp` *(Zone B affiliate placeholder: `https://apify.com?fpr=h9542r`)*
- **BYOK Credit Saver:** Calling Apify directly via Clay's **HTTP API** enrichment column uses your own Apify token (`$5/mo` free Apify credit included) and consumes **0 Clay Data Credits** per lookup.

---

## Method 1: Clay HTTP API Enrichment Column (Row-by-Row, 2-Minute Setup)

1. In your Clay table, click **Add Enrichment -> HTTP API**.
2. Set **Method** to `POST`.
3. Set **Endpoint URL** to:
   ```text
   https://api.apify.com/v2/acts/finnvy~invoice-table-markdown-mcp/run-sync-get-dataset-items
   ```
4. Under **Headers**, add:
   - `Authorization`: `Bearer {{YOUR_APIFY_TOKEN}}` *(store safely in Clay Credentials / Account Keys)*
   - `Content-Type`: `application/json`
5. Paste into **Body (JSON)**:
```json
{
  "startUrls": [
    {
      "url": "{{Document_URL}}"
    }
  ],
  "maxItems": 10,
  "onlyNewOrChanged": false,
  "enableAiEnrichment": true
}
```
6. Under **Field Paths to Extract** (map clean columns straight into Clay):

| Clay Column Name | JSON Path Expression |
| :--- | :--- |
| `title` | `{{HTTP_API_Response.[0].title}}` |
| `category` | `{{HTTP_API_Response.[0].category}}` |
| `numericValue` | `{{HTTP_API_Response.[0].numericValue}}` |
| `currencyOrUnit` | `{{HTTP_API_Response.[0].currencyOrUnit}}` |
| `structuredTablesJson` | `{{HTTP_API_Response.[0].structuredTablesJson}}` |
| `markdownOrSummary` | `{{HTTP_API_Response.[0].markdownOrSummary}}` |
| `aiExecutiveNote` | `{{HTTP_API_Response.[0].aiExecutiveNote}}` |

### Option B2 — Real-Time Standby Endpoint (`POST /v1/convert`)
For sub-2s row enrichment without spinning up a batch run, call your Actor's Standby Server URL (`GET /health` returns `200 OK` at `$0`):
- **Method & Path:** `POST https://<YOUR_STANDBY_ACTOR_URL>/v1/convert`
- **Headers:** `Authorization: Bearer {{YOUR_APIFY_TOKEN}}`, `Content-Type: application/json`
- **Field Path Mapping Note:** Standby responses return `{"items": [...], "chargedCount": ...}`, so map fields in Clay via `{{HTTP_API_Response.items.[0].title}}` (instead of `[0].title`).
- **JSON Body:**
```json
{
  "urls": [
    "{{Document_URL}}"
  ],
  "enableAiEnrichment": true
}
```

---

## Method 2: Zero-Middleware Push via Clay Webhook (`webhookUrl`)

Use Clay HTTP API enrichment (`POST /v2/acts/finnvy~invoice-table-markdown-mcp/run-sync-get-dataset-items`) or Standby `POST /v1/convert` whenever a new invoice or document URL arrives in your Clay table.

---

## Method 3: Save Credits with BYOK + Caching Rules

- **Enable Conditional Run Formula in Clay:** Set the HTTP API column's *Only run if* formula so empty URLs/domains are skipped before making a request.
- **Deduplicate Inputs Before Sending:** Apify PPE only charges for valid records saved (`$0` on unreachable domains/URLs).
- **Use `onlyNewOrChanged: true` for Recurring Schedules:** Avoid re-paying for unchanged items across daily or weekly syncs.
