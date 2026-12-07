# SEO: when search pages are the engine

Deep dive when the engine check finds a big sitemap, template pages or strong Google traffic. Budget: about $0.05.

## Map the pages (free)

- `robots.txt` → every sitemap index → every sitemap. Count URLs per sitemap and per URL pattern (`/apps/*/integrations/*`, `/templates/*`, `/blog/*`, `/l/*`, `/compare/*`, language folders). Patterns with thousands of URLs are template pages; hand-written pages are the slice left over. For huge sitemaps, count the first and last file and work out the middle, and say so.
- Pages built for one search each (`/ai-logo-generator`, `/best-x`), launch pages (`-intro`), comparison and "alternatives" pages, landing-page folders (`/l/`, `/lp/`, `/go/`).
- Translations: how many pages are copies in other languages.

## Google (treg)

| What | Endpoint | Price | Notes |
|---|---|---|---|
| Organic clicks, ranking keywords, paid clicks and ad budget per month, 12 months | `spyfu.google.domain.overview` with `pastNMonths: 12` | ~$0.012 | US by default; estimates |
| Top keywords by traffic, with the pages they land on and AI Overview flags | `serpstat.google.domain.ranked_keywords`, `size: 40`, sorted by `traff` | ~$0.02 | Count how many show a Google AI Overview and how many link to the domain in it (`snip_url_in_aio`, `snip_fqdn_in_aio`); the same keyword can appear once per ranking URL, so count unique keywords |
| Backlinks and referring domains | `serpstat.web.backlinks.summary` | ~$0.0025 | |
| Most-linked pages | `serpstat.web.site.top_pages` | ~$0.0005 per row | |

Read the 12-month trend as a story: fewer keywords but more clicks usually means a clean-up of thin pages; fewer of both means search is shrinking for them. Note when one page carries a big share of the top searches (Higgsfield: 16 of 40 land on `/apps/face-swap`).

The providers often disagree on size (SpyFu clicks vs Serpstat traffic). Use one source per chart and say the numbers are estimates.

## Chapters this feeds

"Here's how many pages they have", "Here's how they rank on Google", and with AI Overview data "Here's how they rank on AI" (see [ai.md](ai.md)). As the main engine, add "Here's the page machine" (one template, filled in thousands of times, with its URL pattern) and "Here's where their blog sends readers".
