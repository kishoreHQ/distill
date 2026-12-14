# Limitations and caveats

These are limits of the 2026-11-24 snapshot and of Phase 1 code. They are also copied, in shorter form, into `knowledge/risks.yaml` and the daily briefing.

## The sample is not the whole account

Batch A, B, and C each say the search returned chronological slices. Theo, Levels, Julian Goldie, and other high-volume accounts are under-sampled relative to how much they post. Older bands are narrow. Some pinned posts returned "Not Found". Some long posts are truncated at 280 characters in `posts.jsonl`.

## Numbers are mostly self-reported

ARR, MRR, follower counts inside profile essays, placement rates, and refund rates came from the person or from their own site, unless a source is marked secondary. Phase 1 scripts do not re-verify them. Opportunity scores refuse to treat them as Kishore's expected income. The scoring notes say this per file.

Follower counts that appear inside an imported `profile.md` were written by the research bundles. This phase did not add new ones. Arnav Gupta's extra bundle had none, so his profile has none.

## Identity gaps

- `x-aravind` is excluded. The bio in that bundle disclaims its own accuracy.
- `x-wojakcodes` is a pseudonym with no products found. Research status partial. Not on a board.
- Swanand and Ojasvika have no surname in the sources. Ojasvika's product site was JS-rendered and only the title was stored. On 2026-11-26 an official read returned no post older than 2025-10-29. Her timeline looks exhausted. Status stays partial.
- Suman Chakraborty's useful sources are talk listings. His X sample is thin. A 2026-11-26 deepen read added 25 older posts, mostly tool links. Status stays partial.
- Arnav Gupta: a 2026-11-24 post speaks of Railway in the first person, including self-reported template payouts. The bundle README timeline that ends at Meta is still in the sources and is not retracted. YouTube lines still lack speaker labels. `sync.json` still says 200 posts were read; that file was not in the archive. `posts.jsonl` now has the original quotes plus the 2026-11-25 official-API sample, not those 200 rows.
- GitHub logins for some handles could not be tied to the person. The batches say those logins were not used. This phase does not retry that tie.

## Aggregators

`gittrend` (operated by @0xKingsKuan, per the profile) and `x-githubprojects` post other people's repositories. They are in the matrix as signal feeds. A high impression count on an aggregator post is not a person's reach.

## Ethics and terms

The Srinivas ledger includes a secondary source on crawler allegations against Perplexity. DISTILL does not copy that behaviour. `config/sources.yaml` forbids login-wall scraping and anti-bot bypasses. Tom Dörr's feed links dual-use security tools. The devtools board says those links are not build instructions.

## Conflicts of interest

Course sellers, community sellers, and vendor employees are identified on their profiles when the bundle identified them. Boards repeat the conflict next to the advice. That is not a claim about their motives beyond what they sell in public.

## What Phase 1 does not know

Anything posted after the snapshot, except rows a later refresh actually appended. Private conversations. Paywalled newsletters that were not fetched. Whether a sponsorship was paid when the bundle says the field was not requested. The dashboard has no UI.

## 2026-12-13 refresh

Rows appended that day come from an official public X read. The window is 2026-12-11T22:20:56Z to 2026-12-13T00:23:45.939Z. 428 new rows, 26 profiles, no failed handles. This environment did not call the X API. julian-goldie, kushal-gangil, pieter-levels, theo-browne, and tw93 were capped at 50 fetched posts, so older posts in those windows are missing. A deepen pass added 25 older posts for x-wojakcodes, from 2024-08-26, and 25 for ojasvika, back to 2025-09-25. Neither is promoted. Not in this window: dan-koe, harkirat-singh, jyotsna-gupta, mckay-wrigley, mukul-lohar, suman-chakraborty. Post text in `posts.jsonl` is capped at 280 characters. Srinivas's irrelevant-video-model line is his. Theo's nearly $1m line is a loss he states, not revenue, and it does not settle telemetry. Levels states no new MRR. The Stripe sentence names no new figure. Piyush's $1k MRR line names no product. Goldie's no-income line is in this window, and the $39 sale is not an opportunity. Tw93 states no Mole dollar price and no Yado dollar price. The free CLI is not withdrawn. Arnav Gupta's missing 200-post file is still missing. The Meta-versus-Railway gap stays open. The Jev list, the pi-less-yolo blurb, and the aggregator security blurbs are not procedures.

## 2026-12-12 refresh

Rows appended that day come from an official public X read. The window is 2026-12-10T22:20:00Z to 2026-12-12T00:23:28.237Z. 437 new rows, 28 profiles, no failed handles. This environment did not call the X API. julian-goldie, pieter-levels, theo-browne, and tw93 were capped at 50 fetched posts, so older posts in those windows are missing. A deepen pass added 25 older posts for swanand, back to 2024-05-22, and 25 for vatsal-sanghvi, back to 2026-03-08. Neither is promoted. Not in this window: harkirat-singh, jyotsna-gupta, mckay-wrigley, tom-dorr. Post text in `posts.jsonl` is capped at 280 characters. Srinivas's multiagent line is his. Theo's borderline-AGI line is his reading and does not settle telemetry. Levels states no new MRR. The below-$5M line is his reading of Stripe data that was not fetched. Piyush states no new MRR. Goldie's prompts are not opportunities, and the no-promise line is not in this window and is not withdrawn. Tw93 states no Yado dollar price and no Mole dollar price. The free CLI is not withdrawn. Lenny's 100% free line is his price, not revenue. Arnav Gupta's missing 200-post file is still missing. The Meta-versus-Railway gap stays open. The Jev list and the HackBrowserData blurb are not procedures.

## 2026-12-09 refresh

Rows appended that day come from an official public X read. The window is 2026-12-07T22:16:00Z to 2026-12-09T00:20:27.874Z. 508 new rows, 26 profiles, no failed handles. This environment did not call the X API. julian-goldie, kushal-gangil, pieter-levels, and theo-browne were capped at 50 fetched posts, so older posts in those windows are missing. A deepen pass added 25 older posts for arnav-gupta, back to 2018-12-09, and 25 for kushal-gangil, back to 2025-08-24. Neither is promoted. Not in this window: akshay-saini, harkirat-singh, jyotsna-gupta, mckay-wrigley, suman-chakraborty, tom-dorr. Post text in `posts.jsonl` is capped at 280 characters. Srinivas's 67x and 15.7x lines are his. The security posts are not procedures. Saboo's solved-software line is promotional, and the no-human line is a paper summary that was not fetched. Goldie's 328-to-22,443 clicks line is his, and it sits in a window that does not repeat his not-a-promise line. Those prompts are not opportunities. Levels states no new MRR. Piyush's seven-days-to-$1k line does not name the product. Finn states no new ARR. Tw93's about-29刀 line is an estimate, not a current Mole price. The free CLI is not withdrawn. Koe's $10 million is a case-study title, not a verified figure. Arnav Gupta's missing 200-post file is still missing. The Meta-versus-Railway gap stays open.

## 2026-12-08 refresh

Rows appended that day come from an official public X read. The window is 2026-12-06T22:11:58Z to 2026-12-08T00:14:52.186Z. 453 new rows, 25 profiles, no failed handles. This environment did not call the X API. julian-goldie, pieter-levels, and tw93 were capped at 50 fetched posts, so older posts in those windows are missing. A deepen pass added 25 older posts for vatsal-sanghvi, back to 2026-03-14, and 25 for x-wojakcodes, back to 2024-08-26. Neither is promoted. Not in this window: akshay-saini, harkirat-singh, jyotsna-gupta, mckay-wrigley, mukul-lohar, suman-chakraborty, tom-dorr. Post text in `posts.jsonl` is capped at 280 characters. Srinivas's trial counts, the about-103-minute median, and the billion-tokens-a-day line are each the author's. The security posts are not procedures. The Bumblebee repo was not fetched. Goldie's $39 a month sale and the 20-to-1,387 clicks line are his, and they sit next to his own not-a-promise line. Those prompts are not opportunities. Levels states no new MRR. Piyush's 77-customer line does not name the product. Finn states no new ARR. Tw93 states no Mole dollar price. Arnav Gupta's missing 200-post file is still missing. The Meta-versus-Railway gap stays open.

## 2026-12-06 refresh

Rows appended that day come from an official public X read. The window is 2026-12-04T22:12:34Z to 2026-12-06T00:12:34.519Z. 346 new rows, 23 profiles, no failed handles. This environment did not call the X API. julian-goldie, kushal-gangil, and theo-browne were capped at 50 fetched posts, so older posts in those windows are missing. Deepen passes for kushal-gangil and ojasvika returned no older posts. Neither is promoted. Not in this window: akshay-saini, dan-koe, harkirat-singh, jyotsna-gupta, mckay-wrigley, piyush-sachdeva, suman-chakraborty, swanand. Post text in `posts.jsonl` is capped at 280 characters. Srinivas's 8.59 trillion line and Saboo's 100 trillion line are each the author's. This file does not reconcile them. Theo's load percentages are his and do not settle telemetry. Levels states no new MRR. Finn states no new ARR. Goldie's no-income line is in this window, and the 30-day hook is not an opportunity. Tw93 does not restate a Mole dollar price. Dörr's scanner link and the aggregator security blurbs are not procedures. Arnav Gupta's missing 200-post file is still missing.

## 2026-12-05 refresh

Rows appended that day come from an official public X read. The window is 2026-12-03T22:20:29Z to 2026-12-05T00:20:29.539Z. 336 new rows, 27 profiles, no failed handles. This environment did not call the X API. julian-goldie, pieter-levels, and tw93 were capped at 50 fetched posts, so older posts in those windows are missing. Deepen passes for x-wojakcodes and arnav-gupta returned no older posts. Neither is promoted. Not in this window: akshay-saini, jyotsna-gupta, nav-toor, pavan-belagatti, tom-dorr. Post text in `posts.jsonl` is capped at 280 characters. The 1.11 trillion token line, the 156.81B line, the 100x and 50x lines, the 2.6 million view line, and the 5,000-line line are the authors' own. $100 versus $5,000 is 50 times, which matches the 50x reply and not the 100x wording. Piyush's numbers image was not read. Goldie's income prompts sit next to his own results-are-not-guaranteed line. The serve-sim blurb and the incident hook that cuts off are not procedures. Arnav Gupta's missing 200-post file is still missing.

## 2026-12-03 refresh

Rows appended that day come from an official public X read. The window is 2026-12-01T22:15:37Z to 2026-12-03T00:15:37.113Z. 497 new rows, 28 profiles, no failed handles. This environment did not call the X API. julian-goldie was capped at 75 fetched posts, so older posts in that window are missing. Suman Chakraborty received 25 older posts back to 2025-01-10. They are mostly links, plus a VMware farewell that matches the role already recorded, so his research status stays partial. Ojasvika's deepen pass returned no older posts. Swanand has 11 daily rows. Arnav Gupta, Vatsal Sanghvi, Kushal Gangil, and x-wojakcodes stay partial. The Meta-versus-Railway gap stays open. Post text in `posts.jsonl` is capped at 280 characters. The 48,000-request line, the $800 MRR line, the $600-a-day line, the Gemini price comparison, and the seven-day power-user line are the authors' own. Piyush's MRR line does not name the product. Goldie's income prompts sit next to his own "not a promise" line. The security write-up was not fetched, so the incident thread is not a procedure. Tom Dörr's architecture-map link is not a procedure. Arnav Gupta's missing 200-post file is still missing.

## 2026-12-02 refresh

Rows appended that day come from an official public X read. The window is 2026-11-30T22:12:00Z to 2026-12-02T00:13:54.144Z. 472 new rows, 25 profiles, no failed handles. This environment did not call the X API. julian-goldie and pieter-levels were capped at 75 fetched posts, so older posts in their windows are missing. Arnav Gupta received 25 older posts back to 2018-12-14. They are Vue-library and Coding Blocks history, so his research status stays partial and the Meta-versus-Railway gap stays open. Kushal Gangil received 25 older posts back to 2025-08-25. They are cheat sheets and a syllabus, so his status stays partial. Ojasvika, Vatsal Sanghvi, and x-wojakcodes received daily rows and stay partial. Suman Chakraborty and Swanand were not in this window. Post text in `posts.jsonl` is capped at 280 characters. Dollar figures, the $750 MRR line, the $15.20-instead-of-$19 line, the 7,599-agent count, the hundreds-of-suppliers line, and the $1M policy line are the authors' own. Piyush's MRR line does not name the product. Goldie's income prompts sit next to his own no-guarantee line. The Antigravity terms page was not fetched, so Saboo's permission sentence and Steinberger's violation sentence are both unread against the page. Tom Dörr's Three.js link is not a procedure. Arnav Gupta's missing 200-post file is still missing.

## 2026-11-30 refresh

Rows appended that day come from an official public X read. The window is 2026-11-28T22:20:19Z to 2026-11-30T00:20:19.017Z. 462 new rows, 25 profiles, no failed handles. This environment did not call the X API. pieter-levels was capped at 75 fetched posts, so older posts in his window are missing. Suman Chakraborty received 50 older posts. They are mostly tool links, plus one stateless-versus-stateful sentence, so his research status stays partial. Swanand's older read returned nothing. His status stays partial. Arnav Gupta, Vatsal Sanghvi, Kushal Gangil, and Ojasvika also stay partial. Post text in `posts.jsonl` is capped at 280 characters. Dollar figures, the 70/30 token mix, the 9 figure API run rate, the close-to-$10k ARR line, the 39.7x citation line, and the 70-80% API-cost line are the authors' own. Piyush's ARR line does not name the product. Goldie's study figures are his summary of a paper that was not fetched. Ondrej's benchmark accusation was not verified. Dörr's MegaMemory link is not a procedure. Tw93's $15.20 line is not a new price.

## 2026-11-29 refresh

Rows appended that day come from an official public X read. The window is 2026-11-27T22:17:25Z to 2026-11-29T00:13:27.068Z. 347 new rows, 27 profiles, no failed handles. This environment did not call the X API. julian-goldie was capped at 75 fetched posts, so older posts in his window are missing. Kushal Gangil and Ojasvika had a deepen pass that returned no older posts. Their research status stays partial. Swanand, Vatsal Sanghvi, and Arnav Gupta also stay partial. Post text in `posts.jsonl` is capped at 280 characters. Dollar figures, token counts, the 27x automation line, the $1,160 game, the 170% month-over-month line, the 5M Railway user line, the 9x multi-account line, and the 0.01% error rate are the authors' own. Levels' 0.01% sentence and the earlier 4-on-about-4000 sentence do not describe the same fraction unless the list grew, and he does not say it grew. Goldie's 90-day and faceless-channel lines sit next to his own no-guarantee line. Tw93's Mac Mini sentence is not a new dollar price. Tom Dörr's OSINT catalog link is not a procedure. Arnav Gupta's missing 200-post file is still missing.

## 2026-11-27 refresh

Rows appended that day come from an official public X read. The window starts 2026-11-25T22:16:21Z and was collected 2026-11-27T00:19:13Z. 405 new rows, 28 profiles, no failed handles. This environment did not call the X API. Swanand and Vatsal Sanghvi also had a deepen pass that returned no older posts. Their research status stays partial. Post text in `posts.jsonl` is capped at 280 characters. Dollar figures, token counts, the 100B-token day, the $200/mo tier, the 4-in-4000 false-positive line, and the 99.9% followers line are the authors' own. Levels' no-false-positives sentence from the day before and the 4-in-4000 sentence do not say the same thing. Goldie's passive-income prompts sit next to his own no-guarantee line. Arnav Gupta's missing 200-post file is still missing. A reply that mentions a Pi community inside Meta is cut off before a job title.

## 2026-11-26 refresh

Rows appended that day come from an official public X read. The window is 2026-11-24T22:19:55Z to 2026-11-26T00:20Z. Suman Chakraborty also received 25 older posts. Those are mostly tool-link and event posts, so his research status stays partial. Ojasvika's older read returned no post before the repo's oldest row, 2025-10-29. Her official timeline looks exhausted, and her status stays partial. Julian Goldie and Theo Browne were capped at 100 rows. Post text in `posts.jsonl` is capped at 280 characters. Dollar figures, token counts, and the 75% harness line are the authors' own. Theo's telemetry sentences that day do not agree with each other. Arnav Gupta's missing 200-post file is still missing.

## 2026-11-25 refresh

Rows appended that day come from an official public X read. The window starts 2026-11-23T22:21:18Z. Two partial profiles also received older rows marked deepen. Theo's file was capped at 125 posts in the collection. Post text in `posts.jsonl` is capped at 280 characters. Dollar figures and token counts in that window are the authors' own.

## 2026-12-14 refresh

Rows appended that day come from an official public X read. The window is 2026-12-12T22:19:18Z to 2026-12-14T00:22:28.138Z. The archive held 382 rows. 25 Kushal Gangil deepen ids were already stored, so 357 rows were appended across 23 profiles. No failed handles. This environment did not call the X API. julian-goldie, theo-browne, and tw93 were capped at 50 fetched posts, so older posts in those windows are missing. A deepen pass added 25 older posts for arnav-gupta, back to 2018-12-03. He is not promoted. Not in this window: harkirat-singh, jyotsna-gupta, lenny-rachitsky, mukul-lohar, nav-toor, peter-steinberger, suman-chakraborty, tom-dorr, x-wojakcodes. Post text in `posts.jsonl` is capped at 280 characters. Srinivas's 100B and 200B lines are his. Theo's 137x line is his measurement and does not settle telemetry. Levels states no new MRR. Piyush states no dollar MRR. Goldie's no-income line is in this window, and the faceless-page prompt is not an opportunity. Tw93's CI figures are his bill, not a Mole price. The free CLI is not withdrawn. Arnav stays partial. The Meta gap stays open. Ojasvika, Kushal, Swanand, and Vatsal stay partial.
