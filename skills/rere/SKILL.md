---
name: rere
description: "RERE, reverse engineer revenue engines: find out how a company gets its customers, from every way in to the free sign-up. Use when someone wants to tear down, reverse engineer or study a company's marketing, growth engine, ads, UGC and creators, social media, influencer campaigns, landing pages, funnel, SEO, AI search or tracking (\"how does Notion get customers?\", \"rere stripe.com\", \"teardown of linear.app\", \"what ads does Ramp run?\", \"how does Higgsfield use creators?\"). First checks which channels actually drive the company (search, ads, social and creators, content, AI, partners), then goes deep where they do. Answers right in the chat: the teardown in plain words, every number with its source. Paid data comes from treg.to (pay per call, new accounts get $1 free, about one full teardown); without treg it runs on free sources and says what it couldn't measure."
---

# RERE · reverse engineer revenue engines

Give it a domain. Answer with how that company gets its customers: what actually drives them, the posts, ads or pages that work, how they track it, the flow to the sign-up, and how to beat them. Every number sourced, every ad and post real.

Companies lean on different channels. One runs on search pages, one on ads, one on creators who post for it. So RERE first checks which channels carry the company, then spends its time and money there.

## What you hand back

Your reply is the teardown, as text in the chat. Don't build a page and don't write files. If the user asks to keep it, save that same text as one Markdown file.

The reply, in this order (details in [references/chapters.md](references/chapters.md)):

1. **"How {Company} gets its customers"**, and one sentence on what you took apart.
2. **What drives them:** the engine check as a small table (channel, weight, why), and one line on where the teardown goes deep.
3. **The short version**: five bullets, one finding each, a bold lead-in, numbers included.
4. **The chapters**, shaped by the engine: most of them about the main engine, one per supporting channel, a line for the absent ones.
5. **Sources**, **Not measured** and **Cost** (the total of the paid calls and the treg balance left).
6. The credit line, last: `Made with RERE (github.com/nikzechner/rere) by Centipage (centipage.com)`. Keep it unless the user asks you to drop it.

## Before you start

1. **The domain**, and anything the user wants extra weight on. If they name a channel ("go deep on social"), it gets the deep dive whatever the check says.
2. **Money.** Check treg's `balance` (free). Default cap: $1, a new account's free credit, unless the user names another number. Read each endpoint's price with `catalog_get` (free) before calling, set `max_cost_usd` on every call, and quote anything over $0.10 before you make it. Note every paid call as you go: endpoint, what you asked, call id, cost.
3. **No treg connected?** Tell the user once: treg.to sells the paid data per call (SEO, ad libraries, social data), sign-up gives $1 free, and RERE's plugin already includes the connection (run `/mcp` to sign in). If they'd rather not, run on free sources only and list what needed paid data under "Not measured". Never fill a gap with a guess.

## The run

1. **Read the site** (free): homepage, sign-up, pricing, tracking, A/B tests, sitemaps, files for AI. See [references/channels/site.md](references/channels/site.md). This also gives the first engine signals: page counts, ad pixels, social links, creator or partner programs.
2. **Check the engine** (~$0.02): one or two cheap signals per channel, then score each as main engine, supporting, minor or absent. See [references/engine-check.md](references/engine-check.md). Tell the user the result in one line before the deep dive ("Higgsfield runs on creators; going deep there").
3. **Go deep on the main engine** with its guide: [seo.md](references/channels/seo.md), [ads.md](references/channels/ads.md), [social.md](references/channels/social.md), [content.md](references/channels/content.md), [ai.md](references/channels/ai.md) or [partners.md](references/channels/partners.md). Most of the budget goes here.
4. **One pass per supporting channel**, a few cents each. Minor channels: free sources only. Absent channels: nothing more.
5. **Follow the best flow**: from the main engine's strongest ad, post or page, screen by screen, to the sign-up ([site.md](references/channels/site.md)).
6. **Write the answer** in the shape of [references/chapters.md](references/chapters.md).

If the deep dive shows the check was wrong, move the channel up or down and say so.

## Rules for the content

These came out of real teardowns. They are the difference between a list of facts and a story people share.

1. **Lean into what they actually do.** The main engine gets the depth; an empty channel gets one line, not a chapter. Never pay for a deep dive into a channel the check found empty.
2. **Stop at the free sign-up.** The revenue engine is everything that brings a stranger to the sign-up. Leave out enterprise sales, customer stories, case-study logos and funnels after sign-up.
3. **Start with the big picture.** Chapter 1 names every way in, each with its number and weight, and shows they all end at the same sign-up.
4. **Use the real thing, never made-up ones.** Quote ads and posts word for word, say what's on the picture if you looked, and link each one to its ad-library page or original post so readers can check it. If you can't get an ad's or post's real words, leave it out.
5. **Rank by a signal that fits the channel, and name it.** Ads: a provider's ranking, run time, re-runs. Social: views, comments or likes per 1,000 views. SEO: clicks or traffic. Pages: links or sign-ups they lead to.
6. **Point out reuse.** The same picture in several ads, one hook re-cut by five creators, the words most ads share: repetition shows what works.
7. **Check that a difference is real.** Before saying "X makes it work", check that the ones that didn't work don't also have X. (Every Higgsfield reel asked for a comment; giveaways, not the ask, made the difference.)
8. **Follow the money and the leads.** Take tracked links apart, see who gets the sign-up (the brand or a partner), and list the platforms that hear about it.
9. **Follow the best flow end to end.** The strongest ad, post or page, where it lands, the sign-up: what each says, word for word, and what people tap in between. Then judge the match.
10. **Every number has a source.** Third-party traffic, spend and click numbers are estimates and say so. Never invent a number.
11. **Headlines in plain words**, as you'd say them to a 14-year-old: "Here's how their creator army works", "Here's how they track everything".
12. **Short and easy to scan.** Lead each chapter with the answer, bold the numbers that matter, and use a small table only to compare things. No filler, no recap at the end of a chapter.
13. **End with the playbook**: their gaps, why they matter, and how to beat them.

## Doing it safely

- When you use a browser, hide cookie banners and sign-in prompts with CSS and never click them. Never submit a form, sign up, log in, comment or DM.
- One request per second on their site. Respect robots.txt. The Facebook, LinkedIn and TikTok ad libraries forbid automated access: get ad data through treg's providers and only link to the library pages.
- Show other people's posts as quotes, numbers and links (a still or cover when the answer is saved somewhere that shows pictures). Don't download or rehost their videos.
- Quote numbers with their source. Don't paste raw data dumps into the answer.
