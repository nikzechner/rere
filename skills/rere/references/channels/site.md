# The site: every teardown, always (free)

Whatever the engine, every channel ends on their site. Read it for every company; it costs nothing.

## Homepage

- The first screen's headline, sub-line and buttons, word for word. No headline at all is a finding too.
- The main menu: does it sort visitors by tool, role, industry, job, or by what they make?
- Trust signals further down (security badges, logo bands, user counts) as a checklist. Note when the ads claim proof the homepage doesn't show ("Trusted by 22M+ Creators" in ads only).
- Deals and deadlines on the first screen (sales, countdowns, cashback).

## Sign-up

What it asks for: Google, Apple, email, "Continue with ChatGPT", name, card or not, bonuses ("50 bonus credits for a business email"). Never submit anything.

## Pricing

- Plans, what the free plan includes, what pushes people up (limits, "most popular", deadlines, quizzes).
- Whether monthly or yearly is selected when the page opens, and how much more monthly costs.
- A Markdown or agent version of the page (`/pricing.md`).
- A countdown: note the time it showed. Say whether you checked if it resets.

## Tracking

- Find the tag manager id in the homepage HTML (`GTM-XXXXXXX`) and fetch the public container: `https://www.googletagmanager.com/gtm.js?id=GTM-XXXXXXX`. Without one, fetch the Google tag (`https://www.googletagmanager.com/gtag/js?id=G-XXXXXXX`) and read its key events and Google Ads link.
- List the tags by vendor: ad platforms, analytics, session recording, company lookup, the consent tool.
- Which events go where: sign-up, activation (first project, first Zap switched on…), payment, demo request. Fixed conversion values say what an event is worth to them.
- What waits for consent. With a browser tool, load the page from the EU without accepting and list what fires anyway.
- Analytics on their own subdomain (`e.example.com` for PostHog, a first-party tracking path) and odd tricks (fake page paths as audience pixels, analytics switched off for staff) are worth a line.
- **No ad pixels in the page** is a finding: it usually means tracking happens server-side or through tracked links (see [social.md](social.md)).

## The best flow

Follow the main engine's strongest piece of content to the sign-up: the top ad for an ads company, the top creator video for a creator company, the top-ranking page for an SEO company.

1. Open each step the way people see it: with a browser tool at phone size (390 × 844) for social and creators, desktop for search. Hide cookie banners and sign-in prompts with CSS (`#onetrust-consent-sdk, #CybotCookiebotDialog, [id*="cookie"], #credential_picker_container { display: none !important }`) and never click them. No browser tool? Fetch the HTML.
2. Note each screen's words: headline, sub-line, main button. Then follow the link or button people would use (the ad's link, the link in a creator's bio, the button on the page) and note what the sign-up asks for. Don't submit anything.
3. Note what people tap between steps, and judge the match: does the next screen repeat the promise? **Strong**, **partial**, **weak**, **mismatch**, or **stale** (the promise is out of date, like an ad for a model the site says is gone).
4. If the strongest flow has a weak spot and a better-matched one exists, follow that too ("their biggest flow" and "their best-matched flow").
5. If a big partner's content sends people somewhere else first (their own page, their own course), follow that too: it shows who keeps the lead.

## Blog links

For a few popular posts, count the links in the body: to other posts, to product pages, to sign-up, to other websites. List posts that send most links elsewhere are a finding.
