<p align="center">
  <img src=".github/banner.png" alt="RERE, reverse engineer revenue engines: a skill for Claude Code. Type rere zapier.com and get back how Zapier gets its customers." width="100%">
</p>

# RERE · reverse engineer revenue engines

**Give it a domain. Get back how that company gets its customers.**

RERE is a skill for Claude Code. Point it at any company and it works out every way people find them (search, partners, AI assistants, ads), the ads that work and where they land, the flow from an ad to the sign-up, what the site tracks, and how to beat them. The answer comes right in Claude, in plain words, with a source for every number.

**See what a run finds:** we turned one into [How Zapier gets its customers →](https://centipage.com/teardowns/zapier?utm_source=github&utm_medium=readme&utm_campaign=rere)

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
```

Or call it by name: `/rere:rere stripe.com`.

## What you get

The teardown, as Claude's answer. Here's how the Zapier run starts:

> ### How Zapier gets its customers
>
> We took zapier.com apart: its 414,466 pages, its ads, everything it tracks and how it shows up in AI answers.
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

Up to 15 chapters, in this order. It drops any chapter it has no data for.

| # | Chapter | What it shows |
|---|---|---|
| 1 | How they grow | Every way in, ending at the free sign-up |
| 2 | Their homepage | Who it talks to, and the trust signals |
| 3 | Their pages | How many, and how many come from templates |
| 4 | Google | Clicks and keywords over a year, the searches that send the most people |
| 5 | AI search | How often Google's AI answer cites them, and what they publish for AI agents (`llms.txt`, MCP) |
| 6 | Ad spend | Every ad platform they pay, with spend estimates |
| 7 | Their best ads | The real ads, ranked, each linked to its ad library page |
| 8 | Landing pages | Where ad clicks land, and whether the page matches the ad |
| 9 | Their best flow | From ad to sign-up, step by step |
| 10 | Tracking | Which ad platforms hear about sign-ups, activations and payments |
| 11 | Their tools | The stack by layer, and what's missing |
| 12 | Pricing | The plans and the push to upgrade |
| 13 | Their blog | Whether posts send readers to the product |
| 14 | Elsewhere | YouTube, Reddit, partner directories |
| 15 | How to beat them | Each gap, why it matters, and the play |

## What it costs

Reading the site itself (pages, tracking, pricing, the flow) is free. Search and ad numbers come from [treg.to](https://treg.to), which sells data per call, so a teardown costs cents instead of a stack of monthly subscriptions. New treg accounts get $1 of free credit.

| Run | Adds | Cost |
|---|---|---|
| Free | Site map, homepage, pricing, tracking, the flow, the files for AI agents | $0 |
| Lean | Google rankings, Meta and Google ads with their real copy | about $0.10–0.30 |
| Full | Ad spend, the strongest ads ranked, where ad traffic lands | about $0.90 |

A full run on zapier.com cost about $0.93. RERE checks your balance first, stops at $1 unless you give it another limit, asks before any call over $0.10, and tells you what the run cost at the end.

**No treg?** RERE still runs on the free sources. Chapters that need paid data are listed as "not measured" instead of guessed.

## How it works

The skill is three Markdown files:

- [`SKILL.md`](skills/rere/SKILL.md): the run, step by step, and the rules
- [`research.md`](skills/rere/references/research.md): where every number comes from, with the treg endpoints and prices
- [`chapters.md`](skills/rere/references/chapters.md): the story, chapter by chapter

The rules came out of real teardowns:

1. Stop at the free sign-up. Enterprise sales, customer stories and life after sign-up stay out.
2. Start with the big picture.
3. Use the real ads, never made-up ones: their real copy, word for word, each linked to its ad library page.
4. Rank the top performers by a signal you can name: run time, re-runs, a provider's ranking.
5. Point out reuse. The picture they keep re-running is the one that works.
6. Follow the best flow from ad to sign-up, and judge whether the page keeps the ad's promise.
7. Source every number. Estimates say so. Never invent one.
8. Write headlines a 14-year-old gets.
9. Keep it short and easy to scan: the answer first, then the facts.
10. End with how to beat them.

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
