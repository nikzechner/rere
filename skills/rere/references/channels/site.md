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

## A/B tests (what they're testing, and what won)

Most testing tools that change the page in the browser ship the whole test list to every visitor, and often with readable names. Reading it is free and shows what the team is working on right now.

1. **Find the tool** in the homepage HTML and scripts:

   | Tool | What to look for | Where the test list is |
   |---|---|---|
   | Optimizely Web | `cdn.optimizely.com/js/{projectId}.js` | In that file: the object after `{"accountId"` holds `layers` (tests), `views` (pages), `audiences`, `events` (goals) |
   | VWO | `dev.visualwebsiteoptimizer.com`, `_vwo_code` | `window._vwo_exp` in a browser; campaign names, often readable |
   | AB Tasty | `try.abtasty.com/{id}.js` | The tag file lists campaigns and variations |
   | Convert | `cdn-*.convertexperiments.com/js/{id}.js` | The tag file lists experiences |
   | PostHog | `/decide` or `/flags` requests, `posthog.init` | The flags call returns flag keys and the version you got |
   | GrowthBook | `cdn.growthbook.io/api/features/{key}` | Public features JSON, unless encrypted |
   | LaunchDarkly, Statsig | `clientstream.launchdarkly.com`, `statsig` | Flag keys (LaunchDarkly) or hashed names (Statsig): usually only worth a line |

   None found is a finding too ("no testing tool in the page; tests, if any, run on the server").

2. **Read the list.** For Optimizely, fetch the file and parse the data object as text; don't run it. The object holds functions (the change code), so swap each `function(...){...}` value for `null`, then parse it as JSON. For each test, write down:
   - the **name** (agencies often use ticket ids and tags like `ZAPC-100 [Sign Up Page][All Devices] No-Surprise Billing`);
   - the **page** (from its view's URL rules) and **who sees it** (its audiences: device, logged out, new visitors, a cookie);
   - the **split** (`weightDistributions`: `endOfRange` out of 10,000). **One version at 10,000 means it won and now goes to everyone.**
   - **QA-only** tests, whose audience is a staff or agency cookie: these are coming next. List them by name and don't try to see them.
   - **A/A tests**, both sides the same, which check the setup.
   - **What a version changes:** the readable words inside its change code ("Free plan includes 100 tasks a month…"). Quote them; that is the version's copy.
   - The **goals** from `events`: sign-up steps, clicks, scroll depth.
3. **Read the history.** The Wayback Machine often has copies of the same file: `https://web.archive.org/cdx/search/cdx?url=cdn.optimizely.com/js/{projectId}.js&output=json&fl=timestamp,length&filter=statuscode:200`. Fetch about two copies a month (`/web/{timestamp}id_/{url}`; some are gzipped) and line up each test's first and last appearance and its split. A test that ends at one version at 100% **won**. A test that leaves the file **ended**: it lost, or it was built into the site. Check the live page before calling it either way.
4. **Who runs it.** Ticket prefixes, a QA cookie name or a support URL in the code often name the agency (Zapier: "Cro Metrics", tickets "ZAPC-…").
5. **What a fresh visitor sees.** Fetch the page 8–10 times as a new visitor and compare the text. Differences point to tests run on the server, which the file can't show.

**Limits to say out loud:** results (conversion rates, sample sizes) are never public, only which version won. Browser-side tests usually wait for cookie consent. Testing tools leave bots and headless browsers out of tests, so an automated browser gets the original page. Don't fake a browser to get in, force versions with cookies, or use a QA cookie. To show a version, quote its words from the change code and screenshot the page it changes. Screenshots of a version come only from the user, in their own browser.

## The best flow

Follow the main engine's strongest piece of content to the sign-up: the top ad for an ads company, the top creator video for a creator company, the top-ranking page for an SEO company.

1. Open each step the way people see it: with a browser tool at phone size (390 × 844) for social and creators, desktop for search. Hide cookie banners and sign-in prompts with CSS (`#onetrust-consent-sdk, #CybotCookiebotDialog, [id*="cookie"], #credential_picker_container { display: none !important }`) and never click them. No browser tool? Fetch the HTML.
2. Note each screen's words: headline, sub-line, main button. Then follow the link or button people would use (the ad's link, the link in a creator's bio, the button on the page) and note what the sign-up asks for. Don't submit anything.
3. Note what people tap between steps, and judge the match: does the next screen repeat the promise? **Strong**, **partial**, **weak**, **mismatch**, or **stale** (the promise is out of date, like an ad for a model the site says is gone).
4. If the strongest flow has a weak spot and a better-matched one exists, follow that too ("their biggest flow" and "their best-matched flow").
5. If a big partner's content sends people somewhere else first (their own page, their own course), follow that too: it shows who keeps the lead.

## Blog links

For a few popular posts, count the links in the body: to other posts, to product pages, to sign-up, to other websites. List posts that send most links elsewhere are a finding.
