# Social and creators: when other people's posts are the engine

Deep dive when the engine check finds big accounts, a branded creator hashtag, a creator or "earn" program, or contests. Budget: a few cents; almost every call here costs $0.001–0.002.

Social has four parts. Cover each one the check found.

## 1. Their own accounts

- **Feeds:** `scrapecreators.instagram.user.posts` with the handle (~$0.002, the last 12 posts with views, likes, comments, captions and covers). TikTok: `treg.tiktok.user.profile` (~$0.001), then their videos. YouTube: `crawl4ai.youtube.search.videos` or the channel's videos (~$0.001).
- **What to note per post:** views, likes, comments, date, the caption's first line (the hook), and the call to action ("Comment 'EDIT' to get the link").
- **What works:** rank by views, and by **comments per 1,000 views** when posts ask for comments. Compare the winners with the rest and name what's different (a price shock, money on the table, a free gift).
- **Check that the difference is real.** Before saying "X gets more comments", check that the weak posts don't also have X. On Higgsfield every reel asked for a comment; giveaways, not the ask, made the difference.

## 2. Creators who post for them (UGC)

- **Find them:** search TikTok for the brand name and for a partner hashtag (`#{brand}partner`, `#{brand}creator`, `#{brand}ambassador`): `scrapecreators.tiktok.search.videos` (~$0.002 per page of 10; pass the returned `cursor` string unchanged for the next page). Search Instagram reels and YouTube the same way. Two or three pages are usually enough.
- **Per video:** creator, followers, views, likes, comments, shares, date, caption, the first frame's text, and TikTok's `is_paid_partnership` flag.
- **The pattern:** account sizes, the hook, hashtags they all use (city tags, `#sidehustle`), languages, the call to action, and how often the platform's paid-partnership label is on. A shared brief shows in the details.
- **Ideas re-cut:** the same hook or format from several creators ("Kids + YT Shorts, explained like a caveman") is a winner the brand keeps paying for.
- **Spread:** total views, the middle video, the share of views from the top few, and how many flopped. Search shows popular videos first, so say the real middle is probably lower.
- **Their creator program:** the brand's "earn", partner or ambassador page, word for word: how creators sign up, what gets paid (per view, per sign-up, a monthly plan), bonuses.

## 3. Big-name partners

- Find them: posts the brand pins or collaborates on, YouTube videos with both names, the big creator's own channel. `scrapecreators.youtube.video.detail` (~$0.002) gives views, likes, comments, the exact date, the description and its links.
- **Their role:** a paid sponsor, an investor or advisor, an affiliate. Check their own announcement and YouTube's paid-promotion flag (`isPaidPromotion`).
- **Who keeps the lead:** follow the links in the description. A link to the brand with tracking tags means the brand gets the lead; a link to the partner's own page, course or newsletter means the partner keeps it.
- **The backlash:** search the partner's name with the brand. Reply videos ("scam", "exposed") and their views belong next to the campaign's views.

## 4. Contests and giveaways

Prize money, how many entries, where entries must be posted ("Post it on X and submit the link" turns every entry into a post about them), and the posts announcing them with their numbers.

## How they track it

- **Follow every link** in creators' bios and in video descriptions, without signing in or submitting anything. Short links on the brand's own domain (`brand.com/s/…`, `/r/…`, `?ref=`) usually redirect with tracking tags: `curl -sI <link>` shows the `location`.
- **Take the link apart:** each tag (`utm_source`, `utm_campaign`, `utm_creator`, `utm_post`, `invite_code`, `ref`…) and what it tells the brand. A per-post code means they can rank creators by sign-ups, not just views.
- **Comment-to-DM:** "Comment X to get the link" turns comments into a lead list. Say you didn't comment to test the reply.
- **No ad pixels plus tracked links** means the tracking lives in the links.

## What you can't see

Sign-ups and revenue per creator, payout rates behind a log-in, the DM a comment triggers. List them under "Not measured" and rank by public numbers (views, comments per 1,000 views, likes per view), naming the signal.

## Showing it

Show real posts, not descriptions: a still of each post (its cover or first frame) with its views, likes, comments and date, and a link to the original. Don't rehost other people's videos. On phones, the best flow starts with the real post on a phone screen.

## Chapters this feeds

"Here's how their creator army works", "Here's how they know which creator brought you", "Here's what works on their own Instagram/TikTok/YouTube", "Here's what happened when {partner} joined", and the best flow from a post to sign-up (see [site.md](site.md)).
