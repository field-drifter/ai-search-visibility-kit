# Does AI search name your brand every time?

Ask an AI search tool "best tool for a small team" twice and you can get two different shortlists. A brand that appears in one answer can be missing from the next, so one check is a thin basis for a decision. This repo has the numbers from a small test of that, and a weekly n8n workflow that asks Gemini and Claude each of your questions several times and sends you a short digest in Slack or by email.

![Benchmark chart](./seo-tools-geo-benchmark-1600x900.png)

## What the test showed

I ran 10 buyer-style prompts (for example "best all-in-one SEO tool for a small SaaS team" and "best alternative to Semrush for link building") twice, about 30 seconds apart, on 20 December 2026. I tracked five tools: Ahrefs, Semrush, Moz, Surfer SEO and Screaming Frog.

- Ahrefs was named in 6 of 10 answers on the first run and 7 of 10 on the second. On 3 of the 10 prompts, whether it was named at all changed between the two runs.
- Across both runs Ahrefs was named in 13 of 20 answers and was named first among the five tracked tools in 9 of those. Semrush was named in 16 of 20 and named first 5 times.
- The answers cited 195 pages. 2 of 195 were on a tool's own site: surfer.ai, cited twice (once per run). ahrefs.com, semrush.com, moz.com and screamingfrog.co.uk had 0 citations. The rest were third-party roundups and review sites. onelittleweb.com appeared in 11 of the 20 answers.
- The cited pages were steadier than the answers: 80 of the 97 unique URLs in the first run were cited again in the second.

[benchmark-results.csv](./benchmark-results.csv) has one row per check (prompt, whether Ahrefs was named, each tool's position, every cited URL), so you can recount any number above.

## What the weekly digest looks like

The checks run on the [AI Search Brand Visibility Tracker](https://apify.com/field_drifter/ai-search-brand-visibility-tracker) Actor on Apify. Each run writes an HTML audit report, and the workflow links to it from the digest.

![Input setup for an audit run](./docs/media/audit-input-setup.png)

![AUDIT_REPORT.html: headline metrics and share of voice](./docs/media/audit-report-summary.png)

![AUDIT_REPORT.html: prompt-by-prompt results and citation gaps](./docs/media/audit-report-stability-and-gaps.png)

To see ready-made checks before setting up your own, open one of these public example tasks:

- [Check if Gemini and Claude recommend HubSpot or its competitors](https://apify.com/field_drifter/ai-search-brand-visibility-tracker/examples/check-if-gemini-and-claude-recommend-hubspot)
- [Find which Notion alternatives Gemini and Claude recommend](https://apify.com/field_drifter/ai-search-brand-visibility-tracker/examples/notion-alternatives-recommended-by-ai)
- [Compare Linear vs Jira in Gemini and Claude answers](https://apify.com/field_drifter/ai-search-brand-visibility-tracker/examples/linear-vs-jira-in-ai-answers)
- [See if AI search recommends Stripe for online payments](https://apify.com/field_drifter/ai-search-brand-visibility-tracker/examples/stripe-payment-recommendations-in-ai-search)

## Running the same check on your brand

The [n8n workflow](./n8n-weekly-ai-brand-visibility-audit.json) runs every Monday at 8:00, or whenever you click **Execute workflow**. By default it asks Gemini and Claude your 5 prompts twice each (`repeats`, 1 to 5). The digest shows:

- how often AI names your brand, and the change since the previous week
- your share of voice next to each competitor
- for how many prompts you are named on every run, on some runs, or never
- the pages AI cites most when it names a competitor instead
- a link to the full `AUDIT_REPORT.html`

If the run cannot start (for example a wrong token), or ends failed or aborted, the workflow sends a short warning instead of an empty digest. The Actor runs in the background while the workflow checks it every 40 seconds, so a long run does not hit the 300-second limit of a synchronous call.

### Setup

1. In n8n choose **Import from File** and pick `n8n-weekly-ai-brand-visibility-audit.json`.
2. Create a **Header Auth** credential named "Apify API token": Name `Authorization`, Value `Bearer YOUR_APIFY_TOKEN`. Select it on **Start Apify run**, **Get run status** and **Get summary record**.
3. Open **Settings** and replace the placeholder brand, domain, competitors and prompts. Leave `demoMode` on `true` for the first run: it returns labelled sample data and is never charged.
4. On **Post digest to Slack**, add your Slack credential and replace `#your-channel` with the name of your channel. The Slack node needs its credential before the workflow can post. If you prefer email, disable the Slack node, then enable **Send digest by email** and add your SMTP credential and addresses.
5. Click **Execute workflow**, check the digest, set `demoMode` to `false`, then activate the workflow.

The workflow was imported and run unchanged in a fresh n8n 2.50.17 with the default demo settings: the import kept every node and connection unchanged, and it started without the earlier Slack channel placeholder error. With an Apify credential added and the Slack node turned off, the demo run produced the sample digest above. Posting to Slack and sending email were not tested, because both need your own credentials.

**What it costs** (Apify pay-per-event; current prices are on the Actor page):

- Hosted Gemini, Hosted ChatGPT (`openai`), and Hosted Claude (`claude`) are $0.08/check (Bronze $0.075, Silver/Gold+ $0.070), plus the $0.005 Actor start fee. Summary report, `AUDIT_REPORT.html`, and `CITATION_GAPS.csv` are included free. Each prompt, engine and repeat counts as one check, so the default 5 prompts x 2 engines x 2 repeats is 20 checks per weekly run.
- Free Apify plan: 10 lifetime free hosted Gemini checks (max 5 per run, no monthly refill, no API key needed). Hosted ChatGPT and hosted Claude require a paid Apify plan, or you can bring your own API key for any engine at the BYOK rate ($0.012/check Free, $0.011 Bronze, $0.010 Silver, $0.009 Gold+). You can also preview with `demoMode: true` at zero cost.
- The workflow caps spending per run at $2 (`maxChargeUsd` in Settings).
- `google_ai_overview` can be added to `engines`, but it runs Apify's public Google AI Overviews Scraper on your account, and some Apify plans cannot start that scraper.

## Use with AI agents (MCP, Agent Skill & n8n AI Agent)

AI agents can call the Actor directly without scraping the Store UI:

- **Direct MCP URL (Claude, Cursor, ChatGPT):**
  `https://mcp.apify.com?tools=field_drifter/ai-search-brand-visibility-tracker`
  Authenticate with `Authorization: Bearer YOUR_APIFY_TOKEN` (or a prepaid token via [Apify AGI / x402](https://docs.apify.com/integrations/x402)).
- **n8n AI Agent (MCP Client Tool node):**
  1. Add an **MCP Client Tool** sub-node to your n8n **AI Agent** node.
  2. Set the endpoint to `https://mcp.apify.com?tools=field_drifter/ai-search-brand-visibility-tracker`.
  3. Choose **Bearer Auth** with your Apify API token.
  The agent can then run on-demand brand audits (start with `demoMode: true` to test without charges).
- **Machine-readable index & Agent Skill:** see [llms.txt](./llms.txt) for a compact input/output reference, or install [skills/ai-brand-visibility-audit/SKILL.md](./skills/ai-brand-visibility-audit/SKILL.md) in Cursor, Claude Code, or Codex.

## If something does not work

Open a [GitHub issue](https://github.com/field-drifter/ai-search-visibility-kit/issues) with the Apify run ID (not your token or API keys) and what you expected to see. Questions about a number in the CSV are welcome there too.

## Start here

Open [benchmark-results.csv](./benchmark-results.csv) and check a few rows against the chart. It needs no account and no cost. If it matches what you see in your own category, import the workflow and run it once with `demoMode: true`.

## License

MIT, see [LICENSE](./LICENSE).

---

Method: 10 buyer prompts run twice via Claude web search API from the US; raw answers and cited URLs are in [benchmark-results.csv](./benchmark-results.csv). Maintained by Field Drifter, author of the Apify Actor; not affiliated with any of the tools named here, and product names belong to their owners.
