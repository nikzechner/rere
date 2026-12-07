# Research: where every number comes from

Work through the steps in order. Free steps first: they tell you what's worth paying for.

**Prices** are treg.to's at the time of writing (December 2026) and change. Always read the current price with `catalog_get` before a call, and if an endpoint name has moved, find it with `catalog_search` by describing the job ("Meta ads by advertiser domain"). `balance`, `catalog_search` and `catalog_get` are free. Any answer you already paid for can be read again for free with `call_result` and its call id.

**The ledger.** Every paid call gets a row in `evidence/ledger.md` as you make it:

```markdown
| # | Endpoint | What was asked | Call id | Cost (USD) | What came back |
|---|---|---|---|---|---|
| 1 | spyfu.google.domain.overview | example.com, US, 12 months | 01a2… | 0.0120 | monthly organic clicks, keywords, paid clicks, ad budget |
```

Add the balance before and after, and a line on anything that came back empty (some empty answers are still charged).

## 1 · Map the site (free)

- **Sitemaps.** `robots.txt` → every sitemap index → every sitemap. Count URLs per sitemap and per URL pattern (`/apps/*/integrations/*`, `/templates/*`, `/blog/*`, `/l/*`, `/compare/*`). Patterns with thousands of URLs are template pages; hand-written pages are the thin slice left over. For huge sitemaps, count the first and last file and work out the middle, and say so. Save `evidence/sitemap-counts.txt`.
- **Homepage.** The first screen's headline, sub-line and buttons, word for word. The main menu (does it sort visitors by tool, role, industry or job?). Trust signals further down (security badges, logo bands, user counts), as a checklist.
- **Pricing.** Plans, what the free plan includes, what pushes people up (limits, deadlines, "most popular" badges), whether monthly or yearly is shown first.
- **Sign-up.** What it asks for (Google, email, name, card or not).
- **Landing-page folders** (`/l/`, `/lp/`, `/go/`, `/vs/`, `/alternatives/`): how many, and what they target.
- **The layer for AI agents.** `/llms.txt`, `/llms-full.txt`, `.md` versions of pages, AI-plugin manifests, an MCP server, "use us from ChatGPT/Claude" pages.

## 2 · Read the tracking (free)

- Find the tag manager id in the homepage HTML (`GTM-XXXXXXX`) and fetch the public container: `https://www.googletagmanager.com/gtm.js?id=GTM-XXXXXXX`. List the tags by vendor: ad platforms (Google Ads, Meta, LinkedIn, Microsoft, Reddit, TikTok, X, Amazon, The Trade Desk, OpenAI...), analytics, session recording, company lookup (Clearbit, 6sense, Warmly...), and the consent tool (OneTrust, Cookiebot...).
- Which events go where: page view, sign-up, the activation event (first project, first workflow switched on...), upgrade/payment, demo request. Conversion tags with a fixed value say what an event is worth to them.
- What waits for consent. If you have a browser tool, load the page from the EU without accepting and list the requests that fire anyway.
- Odd tricks are worth a line: fake page paths fired as audience pixels, a tag per funnel stage.

Save the cleaned tag list as `evidence/tags.txt`.

## 3 · Search (treg, about $0.05)

| What | Endpoint | Price | Notes |
|---|---|---|---|
| Organic clicks, ranking keywords, paid clicks and ad budget per month, 12 months | `spyfu.google.domain.overview` | ~$0.001 per month-row (~$0.012) | US by default; estimates |
| Top keywords by traffic, with the pages they land on | `serpstat.google.domain.ranked_keywords` | ~$0.0005 per row | 40 rows is plenty; check which show a Google AI Overview and whether the domain is cited in it |
| Backlinks and referring domains | `serpstat.web.backlinks.summary` | ~$0.0025 | |
| Most-linked pages | `serpstat.web.site.top_pages` | ~$0.0005 per row | |

Read the 12-month trend as a story: fewer keywords but more clicks usually means a clean-up of thin pages.

## 4 · Ads (treg, $0.05 to $0.70)

### Which platforms

The tags from step 2 tell you which ad platforms they pay. Check each one you can.

### Meta (Facebook and Instagram)

Two routes. Start cheap; add the rich one if the budget allows.

| Route | Endpoint | Price | What you get |
|---|---|---|---|
| Cheap | ScrapeCreators Meta company ads (`catalog_search` "Meta ads by company") | ~$0.002 per page | Ads sorted by impressions, with copy, creative URLs, start dates and landing pages. `status: ALL` adds past ads; empty pages are free |
| Rich | `upspring.ads.advertiser.resolve` | ~$0.37 | Spend and traffic grades (estimates), active ad count, persona/hook/funnel mix, newest ads, their marketing stack |
| Rich | `upspring.ads.search` with order "best" | ~$0.07 | The strongest active ads, ranked |
| Rich | `upspring.ads.landing_page.list.by_advertiser` | ~$0.07 | Landing pages with their share of ad traffic |
| Creatives | AnyAPI `facebook.ad_details` | ~$0.0012 per ad | The real picture or video and the post text for an ad id |

Upspring's analysed ads can be US-only: a country-filtered search may return nothing and still be charged. Download every creative you'll show into `img/ads/` (pictures as WebP or JPEG, videos as MP4 under 3 MB with a poster frame).

### Google

| What | Endpoint | Price |
|---|---|---|
| Search ad copy, keywords and landing pages | `spyfu.google.domain.ad_history` | ~$0.003 per row |
| Creatives from Google's Ads Transparency Center | `adyntel.google.ads.transparency` | ~$0.011 per page |

For older brands, "best" search ads are often years-old brand-defence ads; say so if that's all you get.

### LinkedIn and others

Adyntel LinkedIn ads by domain (~$0.011 per page), single LinkedIn ads with run dates and reach where shown (~$0.001). TikTok and X: search the catalog; many platforms only show ads served in the EU/UK.

### Finding the top performers

Never call an ad "the best" without saying why. Use one or more of:

1. **A provider's strength ranking** (Upspring's "best" order).
2. **Run time.** An ad that has run for months is paying for itself; advertisers switch losers off within days.
3. **Re-runs.** The same picture or idea in several ads is a winner they keep re-cutting. Compare creative files by hash to catch exact reuse.
4. **Reach**, where the ad library shows it (EU/UK transparency data).

Then group the strong ads by idea (pain, use case, customer proof, product demo, partner/creator video) and count the versions of each.

### Links to every ad you show

- Meta Ad Library: `https://www.facebook.com/ads/library/?id=<ad id>`
- Google Ads Transparency: `https://adstransparency.google.com/advertiser/<advertiser id>/creative/<creative id>`
- LinkedIn Ad Library: `https://www.linkedin.com/ad-library/detail/<ad id>`

## 5 · The best flow (free)

1. Pick the strongest ad that has a known landing page. If a different ad's page matches its promise better, follow that one too ("their biggest flow" and "their best-matched flow").
2. Open the landing page at phone size for social ads (viewport 390 × 844, device scale 3) or desktop size for search ads. Hide the cookie banner with CSS (`#onetrust-consent-sdk, #CybotCookiebotDialog, [id*="cookie"] { display: none !important }`); never click it.
3. Screenshot the first screen. Then go where the ad's button leads (usually "Sign up" or "Start free") and screenshot the sign-up's first screen. Don't submit anything.
4. Write down what people tap between screens, and judge the match: does the page repeat the ad's promise? **Strong** (same promise, sign-up right there), **partial**, **weak** (different story), **mismatch**, or **stale** (the ad promises something the site no longer says).
5. Do the same for the other top ads' landing pages (desktop screenshots are enough), so the report can say what share of ad clicks lands on a matching page.

Playwright works well: `devices["iPhone 13"]` with `viewport: { width: 390, height: 844 }`, wait 4 s, add the hide-banner style twice (before and after the wait).

## 6 · Off-site (optional, cents)

| What | Endpoint | Price |
|---|---|---|
| Latest YouTube uploads | `crawl4ai.youtube.channel.videos` | ~$0.001, free on a miss |
| What Reddit says about them | `scrapecreators.reddit.search.posts` | ~$0.002 |
| Partner and integration directories, review sites | free: fetch the pages | |

## What a run costs

| Run | What it covers | Treg cost |
|---|---|---|
| Free | Steps 1, 2, 5 and the off-site pages; search and ads "not measured" | $0 |
| Lean | Adds search (step 3), Meta ads by the cheap route, creatives, Google ads | ~$0.10–0.30 |
| Full | Adds Upspring's spend, ranking and landing-page share | ~$0.90 |

A full run on zapier.com cost about $0.93 in December 2026, ad creatives included, inside the $1 a new treg account gets.
