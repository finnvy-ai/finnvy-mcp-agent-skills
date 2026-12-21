# FINNVY Workflow Bridge Pack (#08)
*Production-grade orchestration modules for B2B intelligence operations.*

- **npm Package:** `n8n-nodes-finnvy`
- **MCP Agent Skills Repository:** [github.com/finnvy-ai/finnvy-mcp-agent-skills](https://github.com/finnvy-ai/finnvy-mcp-agent-skills)

---

## 1) Clay HTTP API Column Recipe
Execute asynchronous actor runs via Apify (`b2b-domain-techstack-company-enricher`) with cost containment (`maxTotalChargeUsd=1.00`).

```http
POST https://api.apify.com/v2/acts/b2b-domain-techstack-company-enricher/runs?token=YOUR_APIFY_TOKEN&maxTotalChargeUsd=1.00
Content-Type: application/json

{
  "domains": ["{{column.domain}}"],
  "maxItems": 20,
  "includeRdapAge": true,
  "onlyNewOrChanged": false,
  "enableAiEnrichment": false
}
```

---

## 2) n8n Creator Portal Production Architecture (17+ Node Pipeline)

### Pipeline Topology
```
[1. Manual Trigger] ─────────┐
                             ├──> [3. Sheet Dedup Lookup] ──> [4. Filter New Domains]
[2. Webhook Trigger] ────────┘                                         │
                                                                       ▼
[6. Error Output Branch] <── [5. Apify HTTP Bearer Auth] <─────────────┘
          │ (Catch Faults)
          ▼
[7. Dead Letter Queue]
          │
          ▼ (Success Path)
[8. Code Diff/Scoring] ──> [9. OpenAI Chat Model] ──> [10. Structured JSON Output Parser]
                                                                       │
                                                                       ▼
[11. Upsert Sheet] ────────────────────────────────────────────────────┤
                                                                       ▼
                                                          [12. 3-Way Switch]
                                                                │  │  │
                      ┌─────────────────────────────────────────┘  │  └────────────────────────────────────────┐
                      ▼                                            ▼                                           ▼
          [13. High-Priority Route]                    [14. Standard Route]                       [15. Audit/Review Route]
                      │                                            │                                           │
                      └─────────────────────────────┬──────────────┴───────────────────────────────────────────┘
                                                    │
                                                    ▼
                                     [16. Aggregate Digest Node]
                                                    │
                                                    ▼
                                      [17. Dispatch Notification]
```

### Node Manifest & Specifications

1. **Manual Trigger** (`n8n-nodes-base.manualTrigger`)
   - Purpose: Initiates manual batch processing runs.
2. **Webhook Trigger** (`n8n-nodes-base.webhook`)
   - Purpose: Receives real-time domain ingestion payloads from external webhooks.
3. **Google Sheets: Dedup Lookup** (`n8n-nodes-base.googleSheets`)
   - Operation: `lookup`
   - Parameters: Checks target tracking sheet for existing domain entries to prevent duplicate runs.
4. **Data Filter** (`n8n-nodes-base.filter`)
   - Condition: Pass items where domain does not exist in the target dataset.
5. **HTTP Request: Apify Execution** (`n8n-nodes-base.httpRequest`)
   - Method: `POST`
   - URL: `https://api.apify.com/v2/acts/b2b-domain-techstack-company-enricher/runs?maxTotalChargeUsd=1.00`
   - Authentication: Bearer Token (`YOUR_APIFY_TOKEN`)
   - Body: Dynamically mapped from incoming domain array.
6. **Error Output Branch** (`n8n-nodes-base.errorTrigger` / Branch Catch)
   - Purpose: Intercepts HTTP 4xx/5xx or timeout events from the Apify execution step.
7. **Dead Letter Queue (DLQ)** (`n8n-nodes-base.googleSheets`)
   - Operation: `append`
   - Purpose: Logs failed domain payloads, error codes, and timestamps for manual triage.
8. **Code: Diff & Scoring** (`n8n-nodes-base.code`)
   - Language: JavaScript
   - Purpose: Parses raw Apify dataset output, computes technology delta metrics, and assigns baseline priority weights.
9. **OpenAI Chat Model** (`@n8n/n8n-nodes-langchain.lmChatOpenAi`)
   - Parameters: Model `gpt-4o`, temperature `0.0`.
10. **Structured JSON Output Parser** (`@n8n/n8n-nodes-langchain.outputParserStructured`)
    - Purpose: Enforces strict typing for tech stack categorization and risk scoring.
11. **Google Sheets: Upsert Record** (`n8n-nodes-base.googleSheets`)
    - Operation: `upsert`
    - Parameters: Matches on domain key, updates enrichment payloads and timestamps.
12. **Switch: 3-Way Router** (`n8n-nodes-base.switch`)
    - Rules: Routes items based on computed priority score (`High`, `Standard`, `Review`).
13. **Route A: High-Priority Queue** (`n8n-nodes-base.noOp`)
    - Purpose: Holds execution context for high-value enterprise domains.
14. **Route B: Standard Queue** (`n8n-nodes-base.noOp`)
    - Purpose: Holds execution context for standard tier domains.
15. **Route C: Audit/Review Queue** (`n8n-nodes-base.noOp`)
    - Purpose: Holds execution context for ambiguous or low-confidence telemetry.
16. **Aggregate Digest** (`n8n-nodes-base.aggregate`)
    - Operation: `aggregateAllItemData`
    - Purpose: Combines processed execution metrics across all three routing branches.
17. **Dispatch Notification** (`n8n-nodes-base.slack` or Webhook)
    - Purpose: Sends execution summary digest (processed counts, error rates, runtime
