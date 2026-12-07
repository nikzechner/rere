---
name: rere
description: "RERE, reverse engineer revenue engines: find out how a company gets its customers, from every way in to the free sign-up. Use when someone wants to tear down, reverse engineer or study a company's marketing, growth engine, ads, landing pages, funnel, SEO, AI search or tracking (\"how does Notion get customers?\", \"rere stripe.com\", \"teardown of linear.app\", \"what ads does Ramp run and where do they land?\"). Answers right in the chat: the teardown in plain words, chapter by chapter, every number with its source. Paid data comes from treg.to (pay per call, new accounts get $1 free, about one full teardown); without treg it runs on free sources and says what it couldn't measure."
---

# RERE · reverse engineer revenue engines

Give it a domain. Answer with how that company gets its customers: every way in, the ads that work and where they land, the flow from ad to sign-up, what they track, and how to beat them. Every number sourced, every ad real.

## What you hand back

Your reply is the teardown, as text in the chat. Don't build a page and don't write files. If the user asks to keep it, save that same text as one Markdown file.

The reply, in this order (details in [references/chapters.md](references/chapters.md)):

1. **"How {Company} gets its customers"**, and one sentence on what you took apart.
2. **The short version**: five bullets, one finding each, a bold lead-in, numbers included.
3. **The chapters**, each a heading in plain words with the answer first and the facts under it, every number with its source.
4. **Sources**, **Not measured** and **Cost** (the total of the paid calls and the treg balance left).
5. The credit line, last: `Made with RERE (github.com/nikzechner/rere) by Centipage (centipage.com)`. Keep it unless the user asks you to drop it.

## Before you start

1. **The domain**, and anything the user wants extra weight on (default: everything up to the free sign-up).
2. **Money.** Check treg's `balance` (free). Default cap: $1, a new account's free credit, unless the user names another number. Read each endpoint's price with `catalog_get` (free) before calling, set `max_cost_usd` on every call, and quote anything over $0.10 before you make it. Note every paid call as you go: endpoint, what you asked, call id, cost.
3. **No treg connected?** Tell the user once: treg.to sells the paid data per call (SEO, ad libraries, spend estimates), sign-up gives $1 free, and RERE's plugin already includes the connection (run `/mcp` to sign in). If they'd rather not, run on free sources only and list every chapter that needed paid data under "Not measured". Never fill a gap with a guess.

## The run

Each step's sources, endpoints and prices are in [references/research.md](references/research.md).

1. **Map the site** (free): sitemaps and URL patterns (how many pages, how many made from templates), homepage, pricing, sign-up, landing-page folders, and the layer written for AI agents (`llms.txt`, `.md` pages).
2. **Read the tracking** (free): the tag manager container, which ad platforms get which events (sign-up, activation, payment), what waits for cookie consent.
3. **Search** (treg, cents): organic clicks and keywords over 12 months, top keywords, AI answers that cite them, backlinks.
4. **Ads** (treg, cents to ~$0.70): every platform they buy, spend estimates, the strongest ads with their real text, where each one lands.
5. **The best flow** (free): follow their strongest ad with a known landing page, step by step, to the sign-up.
6. **Off-site** (optional, cents): YouTube, Reddit, partner directories, review sites.
7. **Write the answer** in the chapter order of [references/chapters.md](references/chapters.md). Drop a chapter you have no data for.

## Rules for the content

These came out of real teardowns. They are the difference between a list of facts and a story people share.

1. **Stop at the free sign-up.** The revenue engine is everything that brings a stranger to the sign-up. Leave out enterprise sales, customer stories, case-study logos and funnels after sign-up.
2. **Start with the big picture.** Chapter 1 names every way in (partners, content, search, AI assistants, ads...), each with its number, and shows they all end at the same sign-up.
3. **Use the real ads, never made-up ones.** Quote each ad's real text and headline word for word, say in a few words what's on the picture if you looked at it, and link the ad to its public ad-library page so readers can check it. If you can't get an ad's real copy, leave that ad out.
4. **Rank the top performers and say why they count.** Use a ranking signal you can name: a data provider's strength ranking, months of run time (advertisers kill losing ads fast), how often an idea or picture is re-run, or reach where the ad library shows it.
5. **Point out reuse.** The same picture in several ads, an idea re-cut eleven times, the words most ads share ("start free", "workflows"): repetition shows what works.
6. **Follow the best flow end to end.** The strongest ad, the page it lands on, the sign-up: what each one says, word for word, and what people tap in between. Then judge the match: does the page repeat the ad's promise?
7. **Every number has a source.** Third-party traffic, spend and click numbers are estimates and say so. Never invent a number.
8. **Headlines in plain words**, as you'd say them to a 14-year-old: "Here's how they rank on AI", "Here's how they track everything", "Here's how many landing pages they use".
9. **Short and easy to scan.** Lead each chapter with the answer, bold the numbers that matter, and use a small table only to compare things (ads, landing pages, plans). No filler, and no recap at the end of a chapter.
10. **End with the playbook**: their gaps, why they matter, and how to beat them.

## Doing it safely

- When you use a browser, hide the cookie banner with CSS and never click it. Never submit a form, never sign up, never log in.
- One request per second on their site. Respect robots.txt. The Facebook, LinkedIn and TikTok ad libraries forbid automated access: get ad data through treg's providers and only link to the library pages.
- Quote numbers with their source. Don't paste raw data dumps into the answer.
