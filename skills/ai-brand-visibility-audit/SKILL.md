---
name: ai-brand-visibility-audit
description: Run an AI search brand visibility audit across Google AI Overviews, Gemini, Claude, ChatGPT, and Perplexity using the Field Drifter Apify Actor via MCP or REST API. Use when checking whether AI answer engines recommend a brand or its competitors, measuring share of voice, or finding citation-gap pages to pitch.
---

# AI Brand Visibility Audit Skill

Use the Apify Actor `field_drifter/ai-search-brand-visibility-tracker` to measure how AI search engines recommend a brand versus competitors, and to extract the exact third-party URLs they cite.

## Connect via Apify MCP (Recommended)

Point your MCP client (Claude Desktop, Cursor, n8n MCP Client Tool, or custom agent) to:

```json
{
  "mcpServers": {
    "ai-brand-visibility": {
      "url": "https://mcp.apify.com?tools=field_drifter/ai-search-brand-visibility-tracker",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

If the agent does not have an Apify account, it can obtain a prepaid token through [Apify AGI (x402)](https://docs.apify.com/integrations/x402).

## Recommended Input Pattern

Batch all buyer prompts into one `prompts` array (one Actor run instead of one call per prompt):

```json
{
  "brandName": "Acme",
  "brandDomain": "acme.com",
  "competitors": ["Globex|globex.com", "Initech|initech.com"],
  "prompts": [
    "best invoicing software for freelancers",
    "Acme vs Globex",
    "top alternatives to Globex for small agencies"
  ],
  "engines": ["gemini", "claude"],
  "repeats": 2,
  "country": "US",
  "includeSummaryReport": true
}
```

### Rules for Cost-Safe Runs

1. **Test first with `demoMode: true`**: returns labelled sample data without calling any AI engine and is never charged.
2. **Default engine needs no API key**: `engines: ["gemini"]` works with the hosted key (10 lifetime free checks on Free Apify plans, max 5 per run, no monthly refill; full capacity on paid plans).
3. **Engine requirements & pricing**:
   - `gemini`: Hosted key included on all plans (10 lifetime free checks on Free plans, max 5/run; $0.08/check on paid plans, Bronze $0.075, Silver/Gold+ $0.070), or pass `geminiApiKey` for the BYOK rate ($0.012/check Free, $0.011 Bronze, $0.010 Silver, $0.009 Gold+).
   - `openai` (ChatGPT) and `claude`: Hosted keys included on paid Apify plans ($0.08/check, Bronze $0.075, Silver/Gold+ $0.070), or pass `openaiApiKey` / `anthropicApiKey` on any plan for the BYOK rate.
   - `google_ai_overview`: Calls Apify's public Google AI Overviews Scraper on your account (requires an Apify plan that can start that scraper; billed at the BYOK rate plus the scraper's own fee).
   - `perplexity`: Requires `perplexityApiKey` (BYOK rate).
   - Actor start is $0.005; summary report, `AUDIT_REPORT.html`, and `CITATION_GAPS.csv` are included free.
4. **Prompt auto-generation**: Omit `prompts` and pass `category` (e.g. `"CRM for small businesses"`) to auto-generate 10 buyer prompts at no extra fee.
5. **Total check math**: `checks = prompts.length * engines.length * repeats`. Set `repeats: 2` or `3` when measuring answer stability.

## Reading the Output

After the run finishes:

1. **Summary JSON** — fetch Key-Value Store record `OUTPUT` for headline metrics:
   - `overall.mentionRatePct`, `overall.shareOfVoicePct`, `overall.citationRatePct`, `overall.averageRank`, `overall.averageVisibilityScore`
   - `citationGaps` (top pages citing competitors but not the tracked brand)
   - `diff` (week-over-week changes when `trackHistory: true`)
2. **Per-check rows** — read the default dataset (`?view=checks`) for each `prompt x engine x repeat` result and its cited URLs.
3. **Deliverables** — link the user to Key-Value Store records `AUDIT_REPORT.html` (self-contained report) and `CITATION_GAPS.csv` (outreach list).
