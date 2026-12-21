# Does AI search name your brand every time?

Ask an AI search tool "best tool for a small team" twice and you can get two different shortlists. A brand that appears in one answer can be missing from the next, so one check is a thin basis for a decision. This repo has the numbers from a small test of that, and a weekly n8n workflow that repeats each question for you and posts the result to Slack.

![Benchmark chart](./seo-tools-geo-benchmark-1600x900.png)

## What the test showed

I ran 10 buyer-style prompts (for example "best all-in-one SEO tool for a small SaaS team" and "best alternative to Semrush for link building") twice, about 30 seconds apart, on 20 December 2026. Each answer came from a Claude Haiku-class model with web search, called through the API from the US, not from the consumer app. I tracked five tools: Ahrefs, Semrush, Moz, Surfer SEO and Screaming Frog.

- Ahrefs was named in 6 of 10 answers on the first run and 7 of 10 on the second. On 3 of the 10 prompts, whether it was named at all changed between the two runs.
- Across both runs Ahrefs was named in 13 of 20 answers and ranked first in 9 of those. Semrush was named in 16 of 20 and ranked first 5 times.
- The answers cited 195 pages. None of them was on ahrefs.com, semrush.com, moz.com, surferseo.com or screamingfrog.co.uk; they were third-party roundups and review sites. onelittleweb.com appeared in 11 of the 20 answers.
- The cited pages were steadier than the answers: 80 of the 97 unique URLs in the first run were cited again in the second.

Treat it as a small sample, not a ranking: two runs, one model family, five tools, and the API rather than the consumer apps. [benchmark-results.csv](./benchmark-results.csv) has one row per check (prompt, whether Ahrefs was named, each tool's position, every cited URL), so you can recount any number above.

## Running the same check on your brand

The [n8n workflow](./n8n-ai-brand-visibility-workflow.json) runs every Monday and asks each of your prompts several times (`repeats`, 1 to 5, default 3). The Slack report lists which prompts name you every time, only sometimes or never, who is named instead when you are missing, and which pages get cited. If a run fails or comes back empty, it posts a warning instead of stopping silently.

Setup takes a few minutes: import the file (Import from File in the n8n menu), add an Apify token as a Header Auth credential named "Apify API token", put your brand, competitors and prompts in the Settings node, and add your Slack credential and channel ID. The checks run on the [AI Search Brand Visibility Tracker](https://apify.com/field_drifter/ai-search-brand-visibility-tracker) Actor on Apify.

**What it costs** (Apify pay-per-event; current prices are on the Actor page):

- Hosted Claude key: needs a paid Apify plan. On Starter it is $0.055 per check, plus $0.09 for the summary report and $0.005 start fee on each run. Each repeat counts as a check, so 10 prompts x 3 repeats is 30 checks, about $1.75 per weekly run.
- Free Apify plan: preview the output with `demoMode: true` (sample data, never charged), or use your own AI key.
- Your own key: $0.012 per check on Apify, plus the same per-run fees, plus whatever your AI provider charges for its API calls.
- To use your own key without putting it in n8n, create an Apify Task for the Actor with the key saved as a secret input, then change the workflow URL to `/v2/actor-tasks/<taskId>/run-sync-get-dataset-items`.
- Keep prompts x repeats at 60 or less per run: Apify's synchronous call stops after 300 seconds. The workflow does not retry automatically, so a timeout cannot start a second billed run.

## If something does not work

Open a [GitHub issue](https://github.com/field-drifter/ai-search-visibility-kit/issues) with the Apify run ID (not your token or API keys) and what you expected to see. Questions about a number in the CSV are welcome there too.

## A low-risk place to start

Open [benchmark-results.csv](./benchmark-results.csv) and check a few rows against the chart. It needs no account and no cost. If it matches what you see in your own category, import the workflow and run it once with `demoMode: true`.

## About this repo

I am the author of the Apify Actor the workflow calls. I am not affiliated with any of the tools named here, and product names belong to their owners.

## License

MIT, see [LICENSE](./LICENSE).
