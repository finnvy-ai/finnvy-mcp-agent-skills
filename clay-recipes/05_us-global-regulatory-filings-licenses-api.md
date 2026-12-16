# 05. SEC EDGAR, FDA 510(k), Recalls & NPI-2 Clay Recipe

- **Actor:** `finnvy/us-global-regulatory-filings-licenses-api`
- **Apify Page:** `https://apify.com/finnvy/us-global-regulatory-filings-licenses-api` *(Zone B affiliate placeholder: `https://apify.com?fpr=h9542r`)*
- **BYOK Credit Saver:** Calling Apify directly via Clay's **HTTP API** enrichment column uses your own Apify token (`$5/mo` free Apify credit included) and consumes **0 Clay Data Credits** per lookup.

---

## Method 1: Clay HTTP API Enrichment Column (Row-by-Row, 2-Minute Setup)

1. In your Clay table, click **Add Enrichment -> HTTP API**.
2. Set **Method** to `POST`.
3. Set **Endpoint URL** to:
   ```text
   https://api.apify.com/v2/acts/finnvy~us-global-regulatory-filings-licenses-api/run-sync-get-dataset-items
   ```
4. Under **Headers**, add:
   - `Authorization`: `Bearer {{YOUR_APIFY_TOKEN}}` *(store safely in Clay Credentials / Account Keys)*
   - `Content-Type`: `application/json`
5. Paste into **Body (JSON)**:
```json
{
  "sources": [
    "sec_edgar",
    "fda_510k",
    "fda_recalls",
    "us_npi_org"
  ],
  "keyword": "artificial intelligence",
  "secForms": "D,8-K,S-1",
  "daysBack": 14,
  "maxItems": 20,
  "onlyNewOrChanged": false,
  "enableAiEnrichment": true
}
```
6. Under **Field Paths to Extract** (map clean columns straight into Clay):

| Clay Column Name | JSON Path Expression |
| :--- | :--- |
| `recordId` | `{{HTTP_API_Response.[0].recordId}}` |
| `registrySource` | `{{HTTP_API_Response.[0].registrySource}}` |
| `entityName` | `{{HTTP_API_Response.[0].entityName}}` |
| `filingOrLicenseType` | `{{HTTP_API_Response.[0].filingOrLicenseType}}` |
| `status` | `{{HTTP_API_Response.[0].status}}` |
| `effectiveDate` | `{{HTTP_API_Response.[0].effectiveDate}}` |
| `aiSignalNote` | `{{HTTP_API_Response.[0].aiSignalNote}}` |
| `officialUrl` | `{{HTTP_API_Response.[0].officialUrl}}` |

---

## Method 2: Zero-Middleware Push via Clay Webhook (`webhookUrl`)

1. In Clay, create a **New Table -> Import -> Webhook** and copy the Clay Webhook URL.
2. Run `finnvy/us-global-regulatory-filings-licenses-api` on an Apify Schedule with `"onlyNewOrChanged": true`, a unique `"deltaNamespace"`, and `"webhookUrl": "<YOUR_CLAY_WEBHOOK_URL>"`.
3. Every newly detected record is pushed automatically as **1 clean JSON row per POST** at **`$0` extra webhook charge** (unlocked on Free & Paid plans).

---

## Method 3: Save Credits with BYOK + Caching Rules

- **Enable Conditional Run Formula in Clay:** Set the HTTP API column's *Only run if* formula so empty URLs/domains are skipped before making a request.
- **Deduplicate Inputs Before Sending:** Apify PPE only charges for valid records saved (`$0` on unreachable domains/URLs).
- **Use `onlyNewOrChanged: true` for Recurring Schedules:** Avoid re-paying for unchanged items across daily or weekly syncs.
