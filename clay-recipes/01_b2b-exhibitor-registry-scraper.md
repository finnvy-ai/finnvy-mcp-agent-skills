# 01. B2B Exhibitor & GLEIF Registry Clay Recipe

- **Actor:** `finnvy/b2b-exhibitor-registry-scraper`
- **Apify Page:** `https://apify.com/finnvy/b2b-exhibitor-registry-scraper` *(Zone B affiliate placeholder: `https://apify.com?fpr=h9542r`)*
- **BYOK Credit Saver:** Calling Apify directly via Clay's **HTTP API** enrichment column uses your own Apify token (`$5/mo` free Apify credit included) and consumes **0 Clay Data Credits** per lookup.

---

## Method 1: Clay HTTP API Enrichment Column (Row-by-Row, 2-Minute Setup)

1. In your Clay table, click **Add Enrichment -> HTTP API**.
2. Set **Method** to `POST`.
3. Set **Endpoint URL** to:
   ```text
   https://api.apify.com/v2/acts/finnvy~b2b-exhibitor-registry-scraper/run-sync-get-dataset-items
   ```
4. Under **Headers**, add:
   - `Authorization`: `Bearer {{YOUR_APIFY_TOKEN}}` *(store safely in Clay Credentials / Account Keys)*
   - `Content-Type`: `application/json`
5. Paste into **Body (JSON)**:
```json
{
  "expoPreset": "custom",
  "startUrls": [
    {
      "url": "https://api.gleif.org/api/v1/lei-records?page[size]=25&filter[entity.legalAddress.country]=US"
    }
  ],
  "maxItems": 25,
  "includeCompanyDetails": true,
  "onlyNewOrChanged": false,
  "enableAiEnrichment": false,
  "deltaNamespace": "clay-exhibitors-weekly"
}
```
6. Under **Field Paths to Extract** (map clean columns straight into Clay):

| Clay Column Name | JSON Path Expression |
| :--- | :--- |
| `companyName` | `{{HTTP_API_Response.[0].companyName}}` |
| `website` | `{{HTTP_API_Response.[0].website}}` |
| `linkedinUrl` | `{{HTTP_API_Response.[0].linkedinUrl}}` |
| `country` | `{{HTTP_API_Response.[0].country}}` |
| `city` | `{{HTTP_API_Response.[0].city}}` |
| `boothNumber` | `{{HTTP_API_Response.[0].boothNumber}}` |
| `categories` | `{{HTTP_API_Response.[0].categories}}` |
| `changeType` | `{{HTTP_API_Response.[0].changeType}}` |

---

## Method 2: Zero-Middleware Push via Clay Webhook (`webhookUrl`)

1. In Clay, create a **New Table -> Import -> Webhook** and copy the Clay Webhook URL.
2. Run `finnvy/b2b-exhibitor-registry-scraper` on an Apify Schedule with `"onlyNewOrChanged": true`, a unique `"deltaNamespace"`, and `"webhookUrl": "<YOUR_CLAY_WEBHOOK_URL>"`.
3. Every newly detected record is pushed automatically as **1 clean JSON row per POST** at **`$0` extra webhook charge** (unlocked on Free & Paid plans).

---

## Method 3: Save Credits with BYOK + Caching Rules

- **Enable Conditional Run Formula in Clay:** Set the HTTP API column's *Only run if* formula so empty URLs/domains are skipped before making a request.
- **Deduplicate Inputs Before Sending:** Apify PPE only charges for valid records saved (`$0` on unreachable domains/URLs).
- **Use `onlyNewOrChanged: true` for Recurring Schedules:** Avoid re-paying for unchanged items across daily or weekly syncs.
