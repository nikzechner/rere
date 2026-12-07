# Chapters: the story, in order

The report and the page tell the same story in the same order. Each chapter answers one question a curious marketer would ask, in plain words. Drop a chapter you have no data for; never pad one.

**Every chapter has:**

- a **kicker**, two or three words in capitals ("THE PAGE MACHINE");
- a **headline** that starts "Here's how/what/where..." and says it like you would to a 14-year-old;
- a **lede**: one or two sentences with the answer;
- one to four **visuals** (page.md says which visual fits which fact);
- at most one **"so what"** line, the insight a reader should take away;
- a **handwritten note** or two where they add something, two to four words each ("all roads lead here", "again and again");
- **sources** under each visual, estimates marked.

## Before chapter 1

- **Title:** "How {Company} gets its customers".
- **Intro:** one sentence on what you took apart ("We took example.com apart: its 12,400 pages, its ads, everything it tracks and how it shows up in AI answers.").
- **The short version** (after chapter 1): five bullets, one finding each, bold lead-in, numbers included.
- **Three hook numbers** for the link preview and the first social slide: the most surprising scale number, the biggest money number, the most surprising mechanic.

## The chapters

| # | Headline | What it answers | Data | Visuals |
|---|---|---|---|---|
| 1 | Here's how {Company} grows | Every way in, and where they all end up | All steps; the free sign-up page | Growth map: sources with their number, ending at a screenshot of the real sign-up form |
| 2 | Here's what their homepage says | Who they talk to and how | Homepage, menu, trust signals | Screenshot with pen marks; menu as cards; trust signals as a checklist |
| 3 | Here's how many pages they have | The page machine: templates vs hand-written | Sitemaps | Big numbers; waffle (100 squares) of page types; URL tree |
| 4 | Here's how they rank on Google | Organic reach, trend, top keywords | SpyFu, Serpstat | Trend lines (indexed); top keywords as chips; before → after numbers |
| 5 | Here's how they rank on AI | AI answers that cite them, the layer written for agents | Serpstat AI Overviews, `llms.txt`, MCP | "N of M" dots; the files they publish for agents; assistant logos |
| 6 | Here's how much they spend on ads | Platforms, spend estimates, countries, formats | Upspring, SpyFu, tags | Spend stats with platform logos; logo cluster of every ad platform with a tag; format split bars |
| 7 | Here are their best ads | The strongest ads, the real creatives, reuse | Ad libraries, creatives | Ad wall ranked #1–#6 with real creatives, "same picture as #3" pills and a link to each ad; ideas over time (versions); the words their ads use most |
| 8 | Here's how many landing pages they use | Where ad clicks land, and whether the page matches the ad | Landing-page share, screenshots | Bars of traffic share by page; ad → page cards with a verdict; full table, folded |
| 9 | Here's their best flow, from ad to sign-up | One tap at a time, what a person sees | Step 5 screenshots | Phones in a row: the ad in a feed, the landing page, the sign-up, with what people tap between |
| 10 | Here's how they track everything | Which events go to which ad platforms, what waits for consent | Tag manager container | Events → tag manager → platforms map; "only after consent" gate; odd tricks as chips |
| 11 | Here's every tool on their site | The stack by layer, and what's missing | Tags, page source | Stack layers with logos; "not found" list |
| 12 | Here's how they get you to pay | Plans, the push to upgrade, deadlines | Pricing page | Plan cards (monthly shown first); countdown for a real deadline |
| 13 | Here's where their blog sends readers | Does content lead to the product? | Link counts from sampled posts | Stacked link bars per post (to blog / to app pages / to sign-up) |
| 14 | Here's where else they show up | YouTube, Reddit, partners, directories | Off-site step | Chips of what people say; cards per channel |
| 15 | Here's how you can beat them | Their gaps and the play for each | Everything above | Playbook rows: gap → why it matters → the play |

## Writing rules

- **Plain words.** Short sentences. No jargon a 14-year-old wouldn't get ("people who click the ad", not "paid traffic cohorts").
- **Numbers carry the story.** Exact where you counted ("414,466 pages"), rounded and marked where estimated ("about $316K a month, estimate").
- **Name the source next to the number** in the report (`(SpyFu, est.)`), and under each visual on the page.
- **Quote, don't paraphrase,** ad and page copy you show; paraphrase only to summarise many ads, and say so.
- **One "so what" per chapter**, never a summary of the chapter.
- **Stop at the free sign-up.** No enterprise sales, customer stories or post-sign-up funnels.
- **The playbook is specific.** "Build one landing page per pain: repeat the ad's headline, show the workflow for that pain, put the sign-up on the page" beats "improve landing pages".

## The report file

`report.md` follows the chapters as `##` headings, each with its findings and sources, then:

- **Sources:** each data provider and what it gave, with "estimate" where it applies.
- **How we did it:** dates, what was fetched live, screenshot rules (banner hidden, never clicked, nothing submitted).
- **What we didn't do:** chapters skipped and why, data you couldn't get.
