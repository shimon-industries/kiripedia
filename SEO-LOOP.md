# SEO + AI-chatbot loop queue

Started 2026-12-05. Goal: maximise clicks from Google, Bing and AI chatbots (ChatGPT, Perplexity, Claude, Gemini).
Baseline: ~30 clicks/day from Google (872 in 28 days), down after the Vercel outage.

Each loop tick: take the top unchecked item, do it, verify live, append to SEO-LOG.md, tick it here.
Deploy only when a tick changed site files; batch small changes. Doctrine still binds: every claim from Kiriakou's own words, no em dashes.

## Queue

- [ ] Bing URL Submission, 100/day, quota resets ~19:15 EST. Ranked list in scratchpad bing_all.txt (home, john-kiriakou, top-click pages, then longest articles). Done: 1-99 (2026-12-05 17:13). Next: 100-199.

- [ ] (tomorrow, cap used today) GSC: request indexing for 10 priority URLs (daily cap). Order: /, /wiki/john-kiriakou/, then top-click pages, then big crawled-not-indexed entities. Track done URLs in the scratch list below.
- [x] 2026-12-05 GSC performance: retitled gust-avrakotos, david-rockefeller-bahrain, kiriakou-gastrectomy (+diabetes); heather already done. The rest of the low-CTR set is a position problem (rank ~8), not a title problem.  export queries with 200+ impressions and CTR under 2%; retitle/re-deck those pages to match the query wording.
- [x] SKIPPED (needs paid Pro plan; .md copies already exist) AI: turn on Cloudflare "Markdown for Agents" if it's free (serves .md to bots asking for text/markdown).
- [x] 2026-12-05 AI: llms.txt: add a "Most-asked questions" section linking the pages that answer the top GSC questions (wife, stomach, prison, Abu Zubaydah, waterboarding).
- [x] CHECKED 2026-12-05: top ledes already open with a direct who/what answer. AI: direct-answer first sentence on the top 50 pages by impressions (who/what + Kiriakou's one-line verdict), so chatbots can quote it.
- [x] CHECKED: every article already has See also + Related blocks (~19 wiki links each). Internal links: link the 378 crawled-not-indexed articles from relevant high-traffic articles and category hubs.
- [x] 2026-12-05 Bing Webmaster: signed in via shimon.industries Google, verified (existing msvalidate tag). Bing knew only 51 URLs (old sitemap index read once 9/27) and 0 AI citations. Submitted sitemap-0.xml (2,000+ URLs). Recheck discovered count + AI Performance in 2 days. Bing Webmaster Tools: check index coverage (ChatGPT search runs on Bing).
- [ ] LOW (Google shows FAQ rich results only for gov/health sites since 2023) People-also-ask: FAQ blocks (Kiriakou-sourced answers) on john-kiriakou, heather-kiriakou, kiriakou-gastrectomy, fci-loretto.

## Recrawl requests done

## Needs Pedro
- Wikidata item for KiriPedia, and backlinks (Reddit, his own channels linking to kiripedia.org) are the real traffic levers now.
