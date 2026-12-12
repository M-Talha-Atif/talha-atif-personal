# Typography

## Typefaces

| Role | Font | Where |
|---|---|---|
| Titles and headings | **Newsreader**, weight 500 (600 only for emphasis) | Page titles, article titles, banner titles |
| Body, labels, controls | **IBM Plex Sans**, weights 400, 500, 600 | Everything else |
| Code and measured data | **IBM Plex Mono** | Code blocks, inline code, file names, timings. Not as a "technical" costume |

Both families load from Google Fonts. On the site they come through `next/font`, so nothing is requested at runtime.
For banners, the HTML links the same families and the render waits for them (`--virtual-time-budget`).

Retired on 2026-12-11: Inter, Satoshi and Space Grotesk.

## Scale on the site

| Style | Size | Notes |
|---|---|---|
| Display (home headline) | 2.15rem to 3.75rem, fluid | Newsreader 500, line height 1.07, tracking -0.02em |
| Title 1 | 2rem to 2.875rem | Page titles |
| Title 2 | 1.55rem to 1.94rem | Section and card titles |
| Title 3 | 1.3rem | Row titles |
| Body | 16px, line height 1.6 | Plex Sans 400 |
| Reading text in articles | 1.15rem, line height 1.7 | Newsreader, never wider than about 60 characters per line |
| Meta | 0.85rem | Plain case, Ink 3 |

## Scale on assets

| Element | Size | Font | Notes |
|---|---|---|---|
| Banner title (1200 by 630) | 60px | Newsreader 500 | Line height 1.08, tracking -1.2px, two lines at most |
| Wide banner title (1584 by 396) | 50 to 54px | Newsreader 500 | Centred |
| Subtitle | 20 to 22px | Plex Sans 400 | Ink 2, one line that names the real tension |
| Brand and category lines | 14px | Plex Sans 400 to 500 | Ink 3, plain case |
| Chips | 14px | Plex Sans 600 | |

## Rules

- No spaced capital labels. A category is plain text in the corner, not a label stacked above the title.
- Headings use `text-wrap: balance` on the site so the last line is never one word.
- Keep reading lines under about 80 characters.
- Body text never goes below 14px on an asset or 16px on the site. Functional text never goes below 11px.
- No em dashes in any text on an image. Rewrite the sentence.
