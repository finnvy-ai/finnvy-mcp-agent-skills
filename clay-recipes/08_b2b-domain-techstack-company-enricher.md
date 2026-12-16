# 08. B2B Domain Tech-Stack, MX/SPF & RDAP Clay Recipe

- **Actor:** `finnvy/b2b-domain-techstack-company-enricher`
- **Apify Page:** `https://apify.com/finnvy/b2b-domain-techstack-company-enricher` *(Zone B affiliate link: `https://apify.com?fpr=h9542r`)*
- **1-Click Workbook:** **[Clone Live Clay Table Template ->](https://app.clay.com/shared-table/share_0tq50yj6fQVgG8AD9Gm)** *(Pre-loaded 25-domain sample table — duplicate to your workspace in 1 click, 0 Clay credits)*
- **BYOK Credit Saver:** Calling Apify directly via Clay's **HTTP API** enrichment column uses your own Apify token (`$5/mo` free Apify credit included) and consumes **0 Clay Data Credits** per lookup.

---

## Method 1: Clay HTTP API Enrichment Column (Row-by-Row, 2-Minute Setup)

1. In your Clay table, click **Add Enrichment -> HTTP API**.
2. Set **Method** to `POST`.
3. Set **Endpoint URL** to:
   ```text
   https://api.apify.com/v2/acts/finnvy~b2b-domain-techstack-company-enricher/run-sync-get-dataset-items
   ```
4. Under **Headers**, add:
   - `Authorization`: `Bearer {{YOUR_APIFY_TOKEN}}` *(store safely in Clay Credentials / Account Keys)*
   - `Content-Type`: `application/json`
5. Paste into **Body (JSON)**:
```json
{
  "domains": [
    "{{Company_Domain}}"
  ],
  "includeRdapAge": true,
  "maxItems": 1,
  "onlyNewOrChanged": false,
  "enableAiEnrichment": true
}
```
6. Under **Field Paths to Extract** (map clean columns straight into Clay):

| Clay Column Name | JSON Path Expression |
| :--- | :--- |
| `domain` | `{{HTTP_API_Response.[0].domain}}` |
| `mailProvider` | `{{HTTP_API_Response.[0].mailProvider}}` |
| `mxRecords` | `{{HTTP_API_Response.[0].mxRecords}}` |
| `detectedTechStack` | `{{HTTP_API_Response.[0].detectedTechStack}}` |
| `techStackCount` | `{{HTTP_API_Response.[0].techStackCount}}` |
| `domainAgeYears` | `{{HTTP_API_Response.[0].domainAgeYears}}` |
| `linkedinUrl` | `{{HTTP_API_Response.[0].linkedinUrl}}` |
| `githubUrl` | `{{HTTP_API_Response.[0].githubUrl}}` |
| `aiQualificationNote` | `{{HTTP_API_Response.[0].aiQualificationNote}}` |

### Option B2 — Real-Time Standby Endpoint (`POST /v1/enrich`)
For sub-2s row enrichment without spinning up a batch run, call your Actor's Standby Server URL (`GET /health` returns `200 OK` at `$0`):
- **Method & Path:** `POST https://<YOUR_STANDBY_ACTOR_URL>/v1/enrich`
- **Headers:** `Authorization: Bearer {{YOUR_APIFY_TOKEN}}`, `Content-Type: application/json`
- **Field Path Mapping Note:** Standby responses return `{"items": [...], "chargedCount": ...}`, so map fields in Clay via `{{HTTP_API_Response.items.[0].domain}}` (instead of `[0].domain`).
- **JSON Body:**
```json
{
  "domains": [
    "{{Company_Domain}}"
  ],
  "includeRdapAge": true,
  "enableAiEnrichment": true
}
```

---

## Method 2: Zero-Middleware Push via Clay Webhook (`webhookUrl`)

1. In Clay, create a **New Table -> Import -> Webhook** and copy the Clay Webhook URL.
2. Run `finnvy/b2b-domain-techstack-company-enricher` on an Apify Schedule with `"onlyNewOrChanged": true`, a unique `"deltaNamespace"`, and `"webhookUrl": "<YOUR_CLAY_WEBHOOK_URL>"`.
3. Every newly detected record is pushed automatically as **1 clean JSON row per POST** at **`$0` extra webhook charge** (unlocked on Free & Paid plans).

---

## Method 3: Save Credits with BYOK + Caching Rules

- **Enable Conditional Run Formula in Clay:** Set the HTTP API column's *Only run if* formula so empty URLs/domains are skipped before making a request.
- **Deduplicate Inputs Before Sending:** Apify PPE only charges for valid records saved (`$0` on unreachable domains/URLs).
- **Use `onlyNewOrChanged: true` for Recurring Schedules:** Avoid re-paying for unchanged items across daily or weekly syncs.

---

## Need a Done-For-You Weekly/Daily B2B Signal Feed ($750–$2,400/mo)?

Skip manual setup and maintenance—**[Submit Custom B2B Data Feed & Clay/n8n Pipeline Brief ->](https://tally.so/r/Dq1k8R)** *(Starter $750/mo · Growth $1,450/mo · Enterprise $2,400/mo)*.
