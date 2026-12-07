# Paid ads: when they buy their reach

Deep dive when the engine check finds their own ads: active Meta ads, a real Google Ads budget, TikTok or LinkedIn ads. Budget: $0.05 to $0.70. If their own pages have no ads, skip the paid reports and write one line: "0 Meta ads from their own page" is a finding.

## Which platforms

The ad pixels from the tracking step and the engine check tell you which platforms they pay. Check each one you can.

## Meta (Facebook and Instagram)

Start cheap; add the rich route only when the cheap one finds ads.

| Route | Endpoint | Price | What you get |
|---|---|---|---|
| Page id | `scrapecreators.x.v1-facebook-adlibrary-search-companies` with the brand name | ~$0.002 | Page ids, Instagram followers. Pick the brand's own page, not fan or reseller pages |
| Cheap | `scrapecreators.x.v1-facebook-adlibrary-company-ads` with `pageId`, `status: ALL` for past ads | ~$0.002 per page, empty pages free | Ads sorted by impressions, with copy, creative URLs, start dates and landing pages |
| Cross-check | `adyntel.meta-ads.library.advertiser` with the domain | ~$0.011, free when empty | The same, by domain |
| Rich | `upspring.ads.advertiser.resolve` | ~$0.37 | Spend and traffic grades (estimates), active ad count, persona/hook/funnel mix, newest ads. **Only when the cheap route found ads.** |
| Rich | `upspring.ads.search` with order "best" | ~$0.07 | The strongest active ads, ranked |
| Rich | `upspring.ads.landing_page.list.by_advertiser` | ~$0.07 | Landing pages with their share of ad traffic |
| Creatives | AnyAPI `facebook.ad_details` | ~$0.0012 per ad | The real picture or video and post text for an ad id |

Upspring's analysed ads can be US-only: a country-filtered search may return nothing and still be charged. To say what's on an ad's picture, open its creative URL and look.

**Ads other people run about them** (resellers, course sellers, partners, competitors): `crawl4ai.meta-ads.library.search` with the domain or brand name (~$0.002). Quote the best ones; a competitor saying "better than {brand}" or a partner co-selling is a finding.

## Google

| What | Endpoint | Price |
|---|---|---|
| Search ad copy, keywords and landing pages | `spyfu.google.domain.ad_history`, `pageSize` 10–25 | ~$0.003 per row |
| Creatives in Google's Ads Transparency Center | `adyntel.google.ads.transparency` | ~$0.011 per page |

Sort the search ads into brand defence (their name and misspellings), competitor names (rivals, model names) and generic searches. For older brands, "best" search ads are often years-old brand-defence ads; say so.

Look at **who** runs the video ads that point to the domain: when it's individuals, not the brand, those are affiliates or creators paying for their own ads (Higgsfield: 700 video ads, none by Higgsfield).

## LinkedIn, TikTok and others

Adyntel LinkedIn ads by domain (~$0.011 per page) and single LinkedIn ads with run dates; `adyntel.tiktok-ads.library.search.company` with `influencer_ads: true` (~$0.022). Many platforms only show ads served in the EU/UK.

## Finding the top performers

Never call an ad "the best" without saying why. Use one or more of:

1. **A provider's strength ranking** (Upspring's "best" order, SpyFu's "Best" sort).
2. **Run time.** An ad that has run for months is paying for itself.
3. **Re-runs.** The same picture or idea in several ads is a winner they keep re-cutting. Compare creative URLs or files.
4. **Reach**, where the ad library shows it.

Then group the strong ads by idea (pain, use case, customer proof, product demo, creator video) and count the versions of each.

## Links to every ad you show

Link to these pages, but don't fetch them yourself: the Facebook, LinkedIn and TikTok ad libraries forbid automated access in their robots.txt. The ad data comes from treg's providers.

- Meta Ad Library: `https://www.facebook.com/ads/library/?id=<ad id>`
- Google Ads Transparency: `https://adstransparency.google.com/advertiser/<advertiser id>/creative/<creative id>`
- LinkedIn Ad Library: `https://www.linkedin.com/ad-library/detail/<ad id>`

## Chapters this feeds

"Here's how much they spend on ads", "Here are their best ads", "Here's how many landing pages they use", and the best flow (ad → page → sign-up, see [site.md](site.md)).
