---
name: rere
description: "RERE, reverse engineer revenue engines: find out how a company gets its customers, from every way in to the free sign-up. Use when someone wants to tear down, reverse engineer or study a company's marketing, growth engine, ads, landing pages, funnel, SEO, AI search or tracking (\"how does Notion get customers?\", \"rere stripe.com\", \"teardown of linear.app\", \"what ads does Ramp run and where do they land?\"). Produces a sourced report, an evidence folder and a visual one-page teardown to share. Paid data comes from treg.to (pay per call, new accounts get $1 free, about one full teardown); without treg it runs on free sources and says what it couldn't measure."
---

# RERE · reverse engineer revenue engines

Give it a domain. Hand back how that company gets its customers: every way in, the ads that work and where they land, the flow from ad to sign-up, what they track, and how to beat them. Every number sourced, every ad real.

## What you hand back

All in `rere/<domain>/` in the user's working folder:

- `report.md`: the teardown in chapters, plain words, every number with its source.
- `evidence/`: the raw material. `ledger.md` lists every paid call (endpoint, what was asked, call id, cost, what came back); raw JSON answers; `sitemap-counts.txt`; the tag list; screenshots.
- `index.html`: the visual teardown, one page you open in a browser and share. Built from [assets/template.html](assets/template.html), with pictures in `img/`.

Say where they are when you finish, with the headline finds in five bullets.

## Before you start

1. **The domain**, and anything the user wants extra weight on (default: everything up to the free sign-up).
2. **Money.** Check treg's `balance` (free). Default cap: $1, a new account's free credit, unless the user names another number. Read each endpoint's price with `catalog_get` (free) before calling, set `max_cost_usd` on every call, and quote anything over $0.10 before you make it. Keep the ledger as you go.
3. **No treg connected?** Tell the user once: treg.to sells the paid data per call (SEO, ad libraries, spend estimates), sign-up gives $1 free, and RERE's plugin already includes the connection (run `/mcp` to sign in). If they'd rather not, run on free sources only and mark every chapter that needed paid data "not measured". Never fill a gap with a guess.

## The run

Each step's sources, endpoints and prices are in [references/research.md](references/research.md).

1. **Map the site** (free): sitemaps and URL patterns (how many pages, how many made from templates), homepage, pricing, sign-up, landing-page folders, and the layer written for AI agents (`llms.txt`, `.md` pages).
2. **Read the tracking** (free): the tag manager container, which ad platforms get which events (sign-up, activation, payment), what waits for cookie consent.
3. **Search** (treg, cents): organic clicks and keywords over 12 months, top keywords, AI answers that cite them, backlinks.
4. **Ads** (treg, cents to ~$0.70): every platform they buy, spend estimates, the strongest ads with their real creatives and text, where each one lands.
5. **The best flow** (free): follow their strongest ad with a known landing page, screen by screen, to the sign-up.
6. **Off-site** (optional, cents): YouTube, Reddit, partner directories, review sites.
7. **Write the report** in the chapter order of [references/chapters.md](references/chapters.md). Drop a chapter you have no data for.
8. **Build the page** from the template, following [references/page.md](references/page.md), then check it at 1440, 1024, 768 and 390 px wide.

If the user asks for social posts afterwards, follow [references/social.md](references/social.md).

## Rules for the content

These came out of real teardowns. They are the difference between a list of facts and a story people share.

1. **Stop at the free sign-up.** The revenue engine is everything that brings a stranger to the sign-up. Leave out enterprise sales, customer stories, case-study logos and funnels after sign-up.
2. **Start with the big picture.** Chapter 1 shows every way in (partners, content, search, AI assistants, ads...) and how they all end at the same sign-up. It opens the page, before any detail.
3. **Show the real ads, never mock-ups.** Use the actual creatives (pictures and videos) with their real post text, headline and button. Download them; don't hotlink. If you can't get a creative, leave that ad out rather than recreating it.
4. **Rank the top performers, link them, and say why they count.** Use a ranking signal you can name: a data provider's strength ranking, months of run time (advertisers kill losing ads fast), how often an idea or picture is re-run, or reach where the ad library shows it. Link every ad you show to its public ad-library page so readers can check it.
5. **Point out reuse.** The same picture in several ads, an idea re-cut eleven times, the words most ads share ("start free", "workflows"): repetition shows what works.
6. **Follow the best flow end to end.** The strongest ad, the page it lands on, the sign-up: a real screenshot of each step (phone size for social ads, since that's where they're seen) and what people tap in between. Then judge the match: does the page repeat the ad's promise?
7. **Every number has a source.** Third-party traffic, spend and click numbers are estimates and say so. Never invent a number to fill a visual; drop the visual.
8. **Headlines in plain words**, as you'd say them to a 14-year-old: "Here's how they rank on AI", "Here's how they track everything", "Here's how many landing pages they use".
9. **One fact, one picture.** Choose the visual that says the fact (the table in page.md). Text only when there's something really important to say.
10. **End with the playbook**: their gaps, why they matter, and how to beat them.

## Doing it safely

- Screenshots: hide the cookie banner with CSS, never click it. Never submit a form, never sign up, never log in.
- One request per second on their site. Respect robots.txt for crawling.
- Ad creatives and screenshots are shown for commentary and keep their source; say where they came from in the page's method section.
- Paid data stays in `evidence/`. The report quotes numbers with their source, not whole data dumps.

## The page's credit line

The template ends with "Made with RERE" and a one-line credit to Centipage, who made it. Keep it unless the user asks to remove it.
