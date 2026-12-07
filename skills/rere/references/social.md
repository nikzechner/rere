# Social posts from a teardown

When the user wants to share the teardown on LinkedIn, Instagram or X, turn its highlights into a set of slides. The page already holds the facts and the visuals; the slides pick the best ten and make each one work on its own.

## The set

About ten slides, one fact each:

1. **Hook.** Fully in the company's brand color. "How {Company} gets its customers" and the three hook numbers from the report.
2. **Rehook.** The most surprising thing you found, as a picture: the ad that says one thing next to the page that says another, or the trick nobody expects.
3. **Rehook.** A number that makes people swipe ("30 of 40 searches show them in Google's AI answer").
4–9. **The best of the rest,** in the page's chapter order: how they grow, the page machine, the ads that work, the best flow on two phones, what they track.
10. **Where to read it all.** The link to the full teardown, and "Made with RERE".

## Rules

- **The first three slides are all hooks.** Each one alone would make someone stop scrolling.
- **Every slide can be shared on its own.** Each has its own headline, a small company logo, the source of its numbers, and nothing that needs the slide before it ("as we saw" never appears).
- **Visual first.** A slide is a picture with a headline. Add text only when it says something really important.
- **Headlines in plain words,** like the page's: "Their best ads use just three pictures".
- **Real ads and real screenshots,** the same as on the page; never mock-ups.
- Keep the handwriting (two to four words, never on text) and the chapter colors, so the set looks like the page.

## Formats

| Where | Size | What changes |
|---|---|---|
| LinkedIn | 1080 × 1350 (4:5), as a PDF document post | Text at least 28 px; the last slide says where the full teardown is |
| Instagram | 1080 × 1350 (4:5) carousel | The profile grid crops posts to 3:4, so keep key content at least 76 px from the left and right edges. Links don't work in captions: the last slide says "Read it free: link in bio" |
| X | 1600 × 900 (16:9), one image per post in a thread | X has no carousels (at most four images a post), so make a ten-post thread. Headline on the left, visual on the right; slide 1 and the ads slide can go full width. No "swipe". The link goes in the last post |

## Building them

Make one HTML file per format with each slide as a fixed-size `<section>`, reusing the template's CSS. Render each section to PNG with Playwright (device scale 1, clip to the section), and for LinkedIn also print the set to a PDF with the page size set to the slide size. Before exporting, check every slide for text that overflows and notes that touch text, the same way `rereCheck()` does on the page.

Ask the user where they want the slides: PNG and PDF files, or in their design tool if one is connected.
