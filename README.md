<p align="center">
  <img src=".github/banner.png" alt="RERE, reverse engineer revenue engines: a skill for Claude Code. Type rere zapier.com and get back how Zapier gets its customers." width="100%">
</p>

# RERE · reverse engineer revenue engines

**Give it a domain. Get back how that company gets its customers.**

RERE is a skill for Claude Code. Point it at any company and it first checks what actually drives it: search pages, ads, creators and social, content, AI assistants or partners. Then it goes deep where the company does: the posts, ads or pages that work, how they track them, the flow to the sign-up, and how to beat them. The answer comes right in Claude, in plain words, with a source for every number.

**See what a run finds:** [How Zapier gets its customers →](https://centipage.com/teardowns/zapier?utm_source=github&utm_medium=readme&utm_campaign=rere) (search and ads) and [How Higgsfield gets its customers →](https://centipage.com/teardowns/higgsfield?utm_source=github&utm_medium=readme&utm_campaign=rere) (creators and social)

## Install

In Claude Code:

```
/plugin marketplace add nikzechner/rere
/plugin install rere@rere
```

Then run `/mcp`, pick the **treg** server and sign in. treg.to is where the search and ad data comes from, and new accounts get $1 free.

## Use

Ask in plain words:

```
rere linear.app
How does Notion get its customers?
What ads does Ramp run, and where do they land?
How does Higgsfield use creators on TikTok?
```

Or call it by name: `/rere:rere stripe.com`.

## What you get

The teardown, as Claude's answer. Here's how the Zapier run starts:

> ### How Zapier gets its customers
>
> We took zapier.com apart: its 414,466 pages, its ads, everything it tracks and how it shows up in AI answers.
>
> **What drives them**
>
> | Channel | Weight | Why |
> |---|---|---|
> | SEO | Main engine | 414,466 pages, about 96% from templates |
> | Paid ads | Supporting | Tags for 10 ad platforms, 361 active Meta ads |
> | AI | Supporting | Zapier MCP, llms.txt, 30 of 40 top searches linked in Google's AI answer |
>
> **The short version**
>
> 1. **Search is the engine.** About 414,000 pages sit in Zapier's sitemaps, and roughly 96% come from templates (sitemaps, 7 Dec 2026).
> 2. **Partners do the linking.** 10,000+ app partners link to their own Zapier page from their sites and docs (zapier.com).
> 3. **AI is the new front door.** 30 of Zapier's 40 biggest searches show a Zapier link inside Google's AI answer (Serpstat, estimate).
> 4. **The ads learn from real use.** Once a visitor accepts cookies, tags for 10 ad platforms hear who signs up, who switches on a Zap and who pays (Google Tag Manager).
> 5. **The gaps:** 78% of Meta ad clicks land on a homepage about AI agents (Upspring, estimate), Reddit talks about price, and old ads keep running.
>
> ### Here's how they rank on Google
>
> In one year Zapier dropped more than half of the searches it shows up for, and still got 63% more clicks (SpyFu, estimate).
>
> *…13 more chapters…*
>
> ### Here's how you can beat them
>
> **The gap:** their ads sell pains, their homepage sells AI agents.
> **Why it matters:** 78% of Meta ad clicks land on a homepage written for people who already build with Claude or ChatGPT, while the strongest ads talk about document overload, lead quality and busywork.
> **The play:** build one landing page per pain. Repeat the ad's headline, show a ready-made workflow for that exact pain, and put the sign-up on the page.

Every answer ends with its sources, what RERE couldn't measure, and what the run cost.

## What it finds

**First, what drives them.** A quick check (about $0.02) scores every channel as the main engine, supporting, minor or absent:

| Channel | What RERE looks at |
|---|---|
| SEO | Pages and templates, Google clicks and keywords, the searches that send people |
| Paid ads | Meta, Google, TikTok and LinkedIn ads, their strongest ads, where they land |
| Social and creators | Their own accounts, creators who post for them, big-name partners, contests, the tracked links behind it all |
| Content | The blog, YouTube, newsletters and courses, and where they send readers |
| AI | Files for AI agents, MCP servers, links in Google's AI answers |
| Partners and community | Integrations, affiliates, resellers, Reddit and their own community |

**Then the teardown leans into it.** The main engine gets three or four chapters, a supporting channel gets one, and an empty channel gets one line ("0 Meta ads from their own page"). Every teardown also covers the homepage, the tracking, the A/B tests they're running (and which versions won), the pricing and the best flow from their strongest ad, post or page to the sign-up, and ends with how to beat them.

## What it costs

Reading the site itself (pages, tracking, pricing, the flow) is free. Search and ad numbers come from [treg.to](https://treg.to), which sells data per call, so a teardown costs cents instead of a stack of monthly subscriptions. New treg accounts get $1 of free credit.

| Run | Adds | Cost |
|---|---|---|
| Free | Site map, homepage, pricing, tracking, A/B tests and their history, the flow, the files for AI agents | $0 |
| Engine check | Scores every channel before any deep dive | about $0.02 |
| Lean | A deep dive on the main engine: Google rankings, ads with their real copy, or creators' and their own posts with their numbers | about $0.05–0.30 |
| Full | Adds ad spend, the strongest ads ranked and where ad traffic lands, for companies that buy their reach | about $0.90 |

A full run on zapier.com cost about $0.93. Higgsfield, which grows through creators, cost about $0.54, and the social deep dive in it under $0.02. RERE checks your balance first, stops at $1 unless you give it another limit, asks before any call over $0.10, and tells you what the run cost at the end.

**No treg?** RERE still runs on the free sources. Chapters that need paid data are listed as "not measured" instead of guessed.

## How it works

The skill is a set of Markdown files:

- [`SKILL.md`](skills/rere/SKILL.md): the run, step by step, and the rules
- [`engine-check.md`](skills/rere/references/engine-check.md): how it scores each channel before spending money
- [`channels/`](skills/rere/references/channels/): one guide per channel (site, SEO, ads, social, content, AI, partners), with the treg endpoints and prices
- [`chapters.md`](skills/rere/references/chapters.md): how the story takes the shape of the engine

The rules came out of real teardowns:

1. Lean into what they actually do. The main engine gets the depth; an empty channel gets one line.
2. Stop at the free sign-up. Enterprise sales, customer stories and life after sign-up stay out.
3. Start with the big picture.
4. Use the real ads and posts, never made-up ones, each linked to where it lives.
5. Rank by a signal that fits the channel, and name it: run time for ads, comments per 1,000 views for posts, clicks for pages.
6. Point out reuse. The idea they keep re-cutting is the one that works.
7. Check that a difference is real before you call it the reason.
8. Follow the money and the leads: take tracked links apart and see who gets the sign-up.
9. Follow the best flow to the sign-up, and judge whether each step keeps the promise.
10. Source every number. Estimates say so. Never invent one.
11. Write headlines a 14-year-old gets.
12. Keep it short and easy to scan.
13. End with how to beat them.

## Without the plugin

Copy `skills/rere` into `~/.claude/skills/`, then add treg:

```bash
claude mcp add --transport http treg https://treg.to/mcp/
```

Other agents that read `SKILL.md` skills can use the same folder.

## Made by Centipage

RERE is made by [Centipage](https://centipage.com/?utm_source=github&utm_medium=readme&utm_campaign=rere): AI agents that find what to improve on your website, make the change and wait for your OK before it goes live.

If RERE saved you a week of research, star the repo so more people find it. Made a teardown with it? Open an issue with the link. We'd love to see it.

## Credits

Data: [treg.to](https://treg.to) by Superdesign.

[MIT](LICENSE)
