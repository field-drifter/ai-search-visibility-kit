# AI search visibility kit

Raw data from a small benchmark of how Claude's web search answers "best SEO tool" questions, plus a free n8n workflow that runs the same kind of check every week and posts it to Slack.

![Benchmark chart](./seo-tools-geo-benchmark-1600x900.png)

## What is in this repo

| File | What it is |
| --- | --- |
| [benchmark-results.csv](./benchmark-results.csv) | One row per check (20 rows): prompt, whether Ahrefs was named, each tool's position, and every cited URL |
| [n8n-ai-brand-visibility-workflow.json](./n8n-ai-brand-visibility-workflow.json) | Weekly n8n workflow: Schedule, Settings, Apify Actor call, Slack report. Import it from the n8n menu (Import from File) |
| [seo-tools-geo-benchmark-1600x900.png](./seo-tools-geo-benchmark-1600x900.png) | The chart above |

## The benchmark

I ran 10 buyer-style prompts (for example "best all-in-one SEO tool for a small SaaS team" and "best alternative to Semrush for link building") twice, about 30 seconds apart, on 20 December 2026. Each answer came from a Claude Haiku-class model with web search, called through the API from the US, not from the consumer app. I tracked five tools: Ahrefs, Semrush, Moz, Surfer SEO and Screaming Frog.

- Ahrefs was named in 6 of 10 answers on the first run and 7 of 10 on the second, but 3 of the 10 prompts changed on whether it appeared at all.
- Over both runs Ahrefs was named in 13 of 20 answers and ranked first in 9 of those. Semrush was named in 16 of 20 and ranked first 5 times.
- The answers cited 195 pages in total. None of them was on ahrefs.com, semrush.com, moz.com, surferseo.com or screamingfrog.co.uk. They were third-party roundups and review sites. onelittleweb.com appeared in 11 of the 20 answers.
- The cited pages were steadier than the answers: 80 of the 97 unique URLs in the first run were cited again in the second.

## Run it on your own brand

The workflow calls the [AI Search Brand Visibility Tracker](https://apify.com/field_drifter/ai-search-brand-visibility-tracker) Actor on Apify. You set your brand, competitors, prompts and `repeats` (1 to 5, default 3), and it reports which prompts name you always, sometimes or never, who shows up when you are missing, and which pages get cited.

Pricing is per check: $0.06 hosted, or $0.012 if you add your own Anthropic key. Each repeat counts as a check. Setup steps are in the sticky note inside the workflow.

## Limits

Two runs, one model family, five tools, and the API rather than the consumer apps, so read it as a small sample and not a ranking. Answers change from run to run, which is the reason the workflow repeats each prompt. I built the Actor, and I am not affiliated with any of the tools named here. Product names belong to their owners.

## License

MIT, see [LICENSE](./LICENSE).
