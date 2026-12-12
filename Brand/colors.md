# Colors

These match the portfolio theme in `Portfolio/my-portfolio/src/app/globals.css`. If the site changes, change this file in
the same sitting. Light is the default. Dark is a switch on the site and is used for assets only when the platform is dark.

## One accent

The site has one colour of its own, a deep green. Everything else is paper, ink and grey rules.

| Token | Light | Dark | Role |
|---|---|---|---|
| Accent | `#1d6b4f` | `#cfffdc` | Primary buttons, links, the big numbers, the one highlighted item in a diagram |
| Accent tint | `#e3efe8` | `#132a20` | Soft background for a highlighted box or a chip |
| Accent rule | `#9cc2b1` | `#3f6b57` | Border of a tinted box, secondary parts of an illustration |

White text on the light accent is 6.4 to 1. Dark paper text on the dark accent is 17 to 1.

## Surfaces and text

| Token | Light | Dark | Role |
|---|---|---|---|
| Paper | `#ffffff` | `#0f1012` | Page and canvas background |
| Sheet | `#f7f7f6` | `#17191c` | Cards, boxes, inputs |
| Ink | `#16181b` | `#eceae4` | Titles and body text |
| Ink 2 | `#3e434a` | `#bdc1c7` | Descriptions and secondary text |
| Ink 3 | `#656a71` | `#8d929a` | Meta lines, captions, the lowest emphasis that still passes contrast |
| Rule | `#e3e3e1` | `#2a2c30` | Hairlines and outer frames |
| Rule 2 | `#cdcdca` | `#3a3d42` | Borders of cards and controls |

## Status colours

Used only where a state needs one, such as a failed step in a diagram or a design goal label. Never as decoration.

| Token | Light | Dark | Role |
|---|---|---|---|
| Amber | `#96480f` | `#e8b48c` | Goal, trade-off and warning labels. Tint `#f6e9de`, rule `#ddb79c` |
| Red | `#a33a2f` | `#f2a093` | A failed or slow step |

## Rules

- Background is always Paper. No gradients, no glow, no dot grid, no blurred blobs.
- Do not use Tailwind or brand stock colours (for example `#3b82f6`, `#ef4444`, `#4285f4`). Use the tokens above.
- Accent is for emphasis, not for large filled areas. A filled accent shape is fine for a single illustration.
- Secondary text uses Ink 2 or Ink 3. Never lower the opacity of a text colour, because it breaks contrast.
- Text and background must pass 4.5 to 1. Large text must pass 3 to 1.
- Old palette, retired on 2026-12-11: near black `#0b0b0d`, mint `#cfffdc` as the main accent, and the blue to purple
  gradient `#7dd3fc` to `#c4b5fd`. Mint now appears only as the accent on the site's dark theme.
