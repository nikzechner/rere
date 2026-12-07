# The page: one fact, one picture

The page is the teardown people share. Build it in `rere/<domain>/index.html` from [../assets/template.html](../assets/template.html): copy the template, keep its CSS and script, and replace the example company ("Acme") chapter by chapter. Pictures go in `img/` next to it. The page is a single file that opens straight from disk, with no build step and no server.

## Set it up

- **Title and description**: "How {Company} gets its customers", and the intro sentence from chapters.md.
- **`--brand`**: the company's own main color (from their logo or CSS). It colors the "N of M" dots and anything that stands for them.
- **One color per chapter.** Each `<section class="ch">` sets `--c` from the palette in the template (`--teal`, `--orange`, `--violet`...). A thing keeps its color everywhere: if ads are green in the growth map, the ads chapter is green.
- **Logos**: `https://cdn.simpleicons.org/<slug>` (brand-colored, sharp) when Simple Icons has the brand; otherwise `https://www.google.com/s2/favicons?domain=<domain>&sz=64`. Simple Icons has dropped some big brands (Slack, OpenAI, LinkedIn, Amplitude...), so check that each logo loads; `rereCheck()` lists the ones that don't.
- **Chapters list and short version** at the top match the chapters you kept.

## Which picture for which fact

Pick the visual that says the fact at a glance. Text goes in a visual only when it says something important.

| The fact | The visual | In the template |
|---|---|---|
| Every way in, ending at the free sign-up | Growth map: each source with its number and logos, lines into one hub, the real sign-up form at the end | `.grow` (`data-wire` draws the lines; turns into a rail on phones) |
| Three or four headline numbers | Big numbers | `.stats` |
| Some out of many ("24 of 40 searches") | Dots, hits in their brand color | `.dots` |
| Shares of a whole (page types) | 100 squares | `.waffle` |
| A few things compared, or shares of traffic | Bars; the one that matters in the chapter color | `.bars`, `.bar.hi` |
| Parts of each thing (where each post's links go) | Stacked bars | `.bar` with several `.fill`s and a `.key` |
| Then vs now | Paired bars with the change | `.compare` |
| Change over time | Lines, indexed to 100 when the series have different units | `.trend` |
| The words they repeat | Word cloud, size by count | `.words` |
| Their ads | Ad wall, ranked, real creatives, reuse pills, a link to every ad | `.adwall` |
| An ad and the page it lands on | Match card with a verdict | `.match` |
| What someone sees, tap by tap | Phones in a row with what they tap between | `.flow` |
| A page and what's on it | Screenshot with pen marks | `.shot-fig` with `.spot` |
| Where their data goes | Events → tag manager → platforms | `.trk`, `.plats` |
| Their tools, by layer | Layers with logo chips; a dashed row for what's missing | `.layers` |
| Plans and prices | Plan cards, as their pricing page shows them | `.plans` |
| Yes/no facts (trust signals) | Checklist | `.check` |
| Many small names (keywords, tools, tricks) | Chips | `.chips` |
| Page patterns (`/apps/*/integrations/*`) | Bars with the pattern as the label | `.bars` |
| The detail behind a visual | A folded table | `details.fold` |
| How to beat them | Playbook rows: the gap, why it matters, the play | `.play` |
| The takeaway of a chapter | One "so what" line | `.sowhat` |

Under every visual: a `.src` line with the source, and `<span class="est">Estimate</span>` when the number is a third party's estimate. If you don't have the data for a visual, drop the visual. Never fill one with made-up numbers.

## Handwriting: notes and pen marks

The blue handwriting makes the page feel like someone went through it with a pen. It only works if it's easy to read.

- **A few notes, two to four words each**, the kind you scribble on a printout: "all roads lead here", "again and again", "just one square". One per visual at most, and only where it adds something.
- **A note never sits on a border or over text.** Put it in its own space: a `.noted` wrapper puts it above the card it's about (`.noted.below` under it, `.noted.left` on the left), or `.note.inline` puts it on its own line inside a card, under the thing it points at. Never position a note absolutely over a card; that's what breaks at other screen widths.
- **Pen marks** (`<span class="pen" data-pen="underline|circle|box|strike">`) on one or two words or numbers per chapter, never a whole sentence.
- **Marks on pictures**: an `<i class="spot" data-pen="circle|box|underline">` inside the picture's wrapper, placed with `left`, `top`, `width` and `height` in % of the picture, so it stays on its target at every size. Measure the spot on the actual screenshot.
- One pen color (`--pen`) everywhere.

## Pictures

- **Screenshots**: hide the cookie banner with CSS, never click it. Phones at 390 × 844, device scale 3; desktops at 1440 × 900, device scale 2. Crop to the part that matters (the sign-up form, the first screen). WebP at quality ~80, under 300 KB each.
- **Ad creatives**: the real files, downloaded into `img/ads/`. Videos as MP4 under 3 MB with a poster frame and `preload="none"`. The post around the creative (its text, headline and button) is the ad's real copy, word for word.
- **Every ad links to its ad-library page** (research.md has the URL formats).
- **Alt text** on every picture, saying what's in it.
- No browser chrome around screenshots unless the address bar tells the reader something (the URL a click lands on).

## Check it at four widths

Open the page in a browser (a browser tool, or Playwright) at **1440, 1024, 768 and 390 px** wide. At each width, take a screenshot and run `rereCheck()` in the console. It lists:

- anything that sticks out of the screen, or a page that scrolls sideways;
- notes that touch text or sit on a border;
- pictures that didn't load;
- ads without a creative or without an ad-library link;
- example text left over from the template ("Acme", `example.com`).

Fix everything it lists, then look at the screenshots yourself: pen marks on their words, the flow swiping on phones, the ad wall swiping below 560 px, nothing cramped. Under automation the page shows everything at once (no scroll-in animation), so full-page screenshots work.

## The credit

The page ends with "Made with RERE" and a line about Centipage, who made RERE. Keep it unless the user asks you to remove it.
