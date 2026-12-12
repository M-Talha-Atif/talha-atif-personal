# Brand Guide for Muhammad Talha Atif

This file is the entry point. It links the other brand files and covers the rules about how assets are put together.

Related files:
- `colors.md` for the palette and where each colour is used
- `typography.md` for fonts, weights and sizes
- `voice.md` for how the writing sounds

The source of truth for the look is the portfolio site (`Portfolio/my-portfolio`). The brand follows the site, not the
other way round. The theme was reset on 2026-12-11. See the retired list at the bottom.

## Identity

- **Name:** Muhammad Talha Atif. On images the short form is **M. Talha Atif**. On the site header it is **Talha Atif**.
- **Role line:** **Senior Full Stack Engineer.** No other taglines on final assets.
- **Address:** `talhaatif.tech` (never the old `talha-atif.vercel.app`)
- **Handle:** @iam-talhaatif
- **Publication:** DevWeekends
- **Written style of the name:** plain text. The old stylised mark `Muhammad Talha Atif();` is retired.

## Naming rules

- Never use the word "Series" and never number episodes.
- No em dashes anywhere in copy or captions.
- No emoji used as icons. If an icon is needed, draw one in a single stroke weight.
- Describe a project as a side project when it is one (Moodly, Memingo).

## Asset types

### 1. Article header (1200 by 630, rendered at 2x)
The cover image for an article, built from `Branding/article-headers/_template.html`.
- White Paper background with a 1px hairline ring behind the illustration.
- Left: title in Newsreader, one short subtitle that names the real tension in the article.
- Illustration: a flat animal in the accent green, with `#9cc2b1` for secondary parts and white features.
- Bottom left: `talhaatif.tech` with a small accent dot, or the name and role line.
- Bottom right: the category as plain text (Reliability, Concurrency and so on). It never sits above the title.
- No glow, no gradient, no dot grid, no drop shadow.

### 2. LinkedIn banner (1584 by 396, rendered at 2x)
Centred title and one line under it, optional chips. Keep text clear of the profile photo area on the lower left.

### 3. Inside-article diagram
No name, handle or category. White Paper, 1px Rule frame, boxes on Sheet with Rule 2 borders, and the single important step
with an accent border and Accent tint. Connectors are Ink 3. Labels are Ink, sub-labels Ink 3. On the site these are built
as `FlowDiagram` blocks, not images.

### 4. Illustrative image
Same base as a diagram. Emoji are not allowed. A short caption in Ink, a sub-caption in Ink 3. The humour must come from an
accurate technical detail.

## Layout constants

- Canvas 1200 by 630 for headers, 1584 by 396 for LinkedIn. Render at a device scale of 2.
- Side margin 76px, bottom margin 44px for the brand and category lines.
- Corner radius 2px for boxes (as on the site), 999px for chips, 50% for rings.

## Build process

Assets are HTML and CSS rendered to PNG with headless Chrome:

```
chrome.exe --headless=new --disable-gpu --hide-scrollbars --window-size=1200,630 --force-device-scale-factor=2 --default-background-color=ffffffff --virtual-time-budget=8000 --screenshot=out.png file:///path/to/file.html
```

Fonts load from Google Fonts, so the render needs a network connection. Keep the HTML source next to the PNG so an
asset can be rebuilt after a change.

## Do not

- Do not add a glow, a blur, a dot grid or a gradient behind anything.
- Do not use a colour that is not in `colors.md`.
- Do not put an unmeasured number on an asset. The banner copy must match what the site says.
- Do not add taglines beyond the role line.

## Retired on 2026-12-11

Near black background `#0b0b0d`, mint `#cfffdc` as the main accent on light assets, the blue to purple gradient glow, the dot
grid, Inter, Satoshi and Space Grotesk, spaced capital labels, the `Muhammad Talha Atif();` mark, and the role line
"Full Stack Engineer" without "Senior".
