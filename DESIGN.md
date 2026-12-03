# Design

<!-- impeccable:design-schema 1 -->

## World

Ice daylight. SkiKG pairs an open pale ice field with cyan rules and a circular mountain-and-cable-car mark. Content sits directly on the page in clear lists and tables, without decorative panels behind text.

Pinned 3 Dec 2026: cyan and white; Oxanium; circular cable-car mountain logo; no cards behind content.

## Palette

| Token | Hex | Role |
| --- | --- | --- |
| ice | `#F3FBFD` | page ground |
| white | `#FFFFFF` | tickets, forms |
| cyan | `#2EC4D6` | primary fill, selection |
| cyan-deep | `#087F90` | links, focus |
| cyan-soft | `#7FE8F2` | selection, hover |
| cyan-mist | `#D7F6FA` | fare chips |
| ink | `#0B3D44` | text (cyan-tinted, not gray) |
| ink-soft | `#1A6570` | secondary text |

## Type

Oxanium variable, 200–800. Self-hosted `static/fonts/Oxanium-Variable.ttf`. Display headings ~4.4rem, tracking −0.035em. Body 1rem.

## Shape

Pills `999px` for buttons. Content is flat on the ice field with thin cyan-tinted dividing rules. The logo is a round badge with two mountain peaks, a cable line, and a gondola.

## Motion

One ease `cubic-bezier(0.22, 1, 0.36, 1)`. Links shift slightly on hover. Respect reduced-motion settings.

## Do not

Decorative cards behind text. Mountain-photo hero. Eyebrow kickers. Icon+title+text card grids. Gray body text. Second typeface. Live bank chrome until the API exists.
