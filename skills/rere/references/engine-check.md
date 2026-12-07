# The engine check: what actually drives them

Every company leans on different channels. Zapier runs on search pages and ads. Higgsfield runs 0 Meta ads and grows through creators, its own reels and a big-name partner. A teardown that gives every channel the same weight spends money on channels that are empty and misses the one that matters.

So before any deep research, spend a few minutes and about $0.02 to score each channel. The score decides which channels get deep chapters, which get one, and which get a single line.

**Prices** are treg.to's at the time of writing (December 2026) and change. Read the current price with `catalog_get` before a call; if an endpoint name has moved, find it with `catalog_search` by describing the job. `balance`, `catalog_search` and `catalog_get` are free, and `call_result` re-reads a paid answer for free.

**Keep a ledger.** Note every paid call as you make it: endpoint, what you asked, call id, cost, what came back. Check the balance before and after; some empty answers are still charged. The answer ends with the total and the balance left.

## The signals

Collect one or two cheap signals per channel. Free ones first.

| Channel | Free signals | Paid signals (cheap) |
|---|---|---|
| **SEO** | Pages in the sitemaps, how many come from templates (see [channels/seo.md](channels/seo.md)) | Google organic clicks and keywords, last month only: `spyfu.google.domain.overview` with `pastNMonths: 1` (~$0.001) |
| **Paid ads** | Ad pixels in the page and tag manager (Meta, TikTok, LinkedIn, Reddit…) | Their own Meta page's ads: find the page id with ScrapeCreators' company search (~$0.002), then its ads (empty answers are free). Google Ads budget from the same SpyFu row. Google's Ads Transparency by domain: `adyntel.google.ads.transparency` (~$0.011, free when empty) |
| **Social and creators** | Social links in the footer; a creator, ambassador, "earn" or affiliate page on their site; short links in creators' bios | Follower counts (the Meta company search above returns Instagram followers; one feed call per account ~$0.002). One TikTok search for the brand name (~$0.002): how many videos, what views, a `#brandpartner`-style hashtag |
| **Content** | Blog size from the sitemap; a newsletter, podcast or course | YouTube search for the brand (~$0.001): their channel's views, and other people's videos about them |
| **AI** | `llms.txt`, `.md` pages, an MCP server, "use us in ChatGPT/Claude" pages, sign-in with ChatGPT | Google AI Overview links, from the Serpstat keywords in the SEO deep dive |
| **Partners and community** | App or integration directories, partner programs, contests with prize money, Discord or forum size | Partners' and resellers' ads that name them (Meta ad search by keyword, ~$0.002) |

## Score each channel

Score the channels against each other, not against fixed numbers: a big company's "supporting" channel can be bigger than a small company's main one. Use the signals you collected and say which one decided it.

- **Main engine:** where most of the effort and the reach is. Usually one channel, at most two. Examples: hundreds of thousands of template pages (SEO), hundreds of active ads and a five-figure monthly budget (paid), a million-follower account plus a paid creator program (social).
- **Supporting:** real activity that feeds the main engine.
- **Minor:** present but small.
- **Absent:** you looked and found nothing. That's a finding in itself: "0 Meta ads from their own page".

A channel can be **active through other people**: creators who post for them, affiliates who run ads for them, partners who link to them. Count that under the channel it happens in, and say who does it.

## Show it

The answer opens with the result, right after the title and the one-sentence intro:

| Channel | Weight | Why |
|---|---|---|
| Social and creators | Main engine | 2.2M Instagram followers; 26 #higgsfieldpartner TikToks with 7.9M views; a paid creator program |
| AI | Supporting | MCP for Claude and ChatGPT; sign in with ChatGPT |
| SEO | Supporting | 13K Google clicks a month, falling (SpyFu, estimate) |
| Paid ads | Minor | ~$10.5K a month on Google, mostly their own name; **0 Meta ads** from their own page |
| Content | Minor | A 381-post blog |

Then say in one line where the teardown goes deep and why ("Most of this teardown is about creators, because that's where Higgsfield's reach comes from").

## What the score decides

| Weight | Chapters | Paid budget |
|---|---|---|
| Main engine | 3–4 deep chapters from its channel guide | Most of the run's budget |
| Supporting | 1 chapter | A few cents |
| Minor | A short section, or a few lines in "How they grow" | Free sources only |
| Absent | One line in "How they grow" and the short version | Nothing |

Never pay for a deep dive into a channel the check found empty. On Higgsfield, a $0.37 Meta ad report on a page with 0 ads bought nothing.

If the deep dive shows the score was wrong (a "minor" channel turns out to be big), move it up and say so in the answer.
