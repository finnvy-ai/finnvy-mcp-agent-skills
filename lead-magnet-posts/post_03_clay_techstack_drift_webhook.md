# Post 3 (Day 5 — Rising Star Blitz #08): Catch Competitor Tech-Stack Migrations Automatically in Clay (`webhookUrl` Unlocked Free)

Best time to pitch a B2B account isn't when they're cold—it's the exact week they **install HubSpot, drop Intercom, migrate to Microsoft 365, or launch on Shopify**.

Here is the 2-minute Clay + Apify delta loop using `finnvy/b2b-domain-techstack-company-enricher`:

1. Paste your **Clay Table Webhook URL** into `webhookUrl` (now unlocked on **Apify Free Plan**, up to 250 domains/run)
2. Set `"onlyNewOrChanged": true` and a unique `"deltaNamespace"` per client
3. Run it on a weekly **Apify Schedule**

Result:
- Clay only receives a row when a domain's `detectedTechStack`, `mailProvider`, or `httpStatus` actually changes
- Zero middleware needed (1 clean JSON row per POST directly into Clay)
- Pairs cleanly with our **APAC/Global Hiring Signals** (`#04`) and **Exhibitor Registry** (`#01`) Actors in one Remote MCP URL

Want the **3-Actor Outbound GTM Clay Template + Sample Tech-Drift Dataset**?

**Comment `"DRIFT"` below** and I'll send the link to `finnvy-mcp-agent-skills`.
