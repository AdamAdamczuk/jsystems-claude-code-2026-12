# Design Guidelines — JSystems brand

Extracted from <https://jsystems.pl/> on 2026-12-03 with the `create-design-system` skill (Playwright CLI, headed Chrome, cookie banner declined). Machine-readable tokens live in [`assets/design-tokens.json`](../assets/design-tokens.json).

## Assets

| File | Purpose |
|---|---|
| [`../assets/homepage.png`](../assets/homepage.png) | Full-page reference screenshot of the homepage (no overlays) |
| [`../assets/logo.svg`](../assets/logo.svg) | JSystems wordmark, colored (`/static/images/logo-colored.svg`) |
| [`../assets/favicon.png`](../assets/favicon.png) | 96×96 favicon — red/grey dot ring |
| [`../assets/design-tokens.json`](../assets/design-tokens.json) | Design tokens (colors, type, spacing, radius, shadows, components) |

> Logo and favicon belong to JSystems. Verify usage rights before redistributing them outside the course.

## Colors

| Token | Value | Usage |
|---|---|---|
| `brand.primary` | `#800000` | Maroon — top bar, primary buttons, links, active nav, accents, icons |
| `brand.primaryHover` | `rgba(128,0,0,0.92)` | Header band behind the logo, hover states |
| `brand.primaryTint` | `rgba(128,0,0,0.10)` | Subtle highlighted backgrounds |
| `brand.accent` | `#006EE9` | Secondary informational accent (links/labels in listings) |
| `brand.success` | `#2E7D32` on `#E8F5E9` | "Termin gwarantowany" / positive badges |
| `brand.warning` | `#F57F17` on `#FFF8E1` | Warning / "few seats left" badges |
| `brand.error` | `#FF7A7A` | Error text on dark surfaces |
| `background.default` | `#FFFFFF` | Main page background, cards |
| `background.dark` | `#111827` | Dark sections (hero, guaranteed-dates list) |
| `background.darker` / `darkest` | `#0D1117` / `#0B0F1A` | Deepest dark panels |
| `background.glass` | `rgba(255,255,255,0.15)` | Glass chips/pills on dark backgrounds |
| `background.overlay` | `rgba(0,0,0,0.45)` | Image overlays |
| `text.primary` | `#000000` | Body text on white |
| `text.secondary` / `muted` | `#555555` / `#888888` | Secondary and meta text |
| `text.onDark` | `#FFFFFF` | Text on maroon/dark |
| `text.onDarkSecondary` / `onDarkMuted` | 85% / 50% white | Secondary text on dark |
| `border.light` | `#E6E6E6` | Borders of white circular controls, dividers |

## Typography

- **Family:** `Poppins, "Poppins Fallback", Arial, sans-serif`, loaded from Google Fonts (weights 400, 500, 700, 800 + italics 400/700). The site defines a metric-matched `Poppins Fallback` on local Arial. No self-hosted brand fonts were downloaded — load Poppins from Google Fonts (OFL license) or self-host it from the official Google Fonts release.
- Font Awesome 6 is used for icons (self-hosted on the site; not copied).

| Weight token | Value | Usage |
|---|---|---|
| regular | 400 | Body text |
| medium | 500 | Sub-navigation links |
| semibold | 600 | Card buttons, footer CTAs |
| bold | 700 | Main nav, primary buttons, H3 |
| extrabold | 800 | H2, hero motto |

| Size token | Value | Usage |
|---|---|---|
| sm | 14px | Meta, badges |
| base | 16px | Body |
| md | 17px | Top bar, inputs, card buttons |
| lg | 18px | Main nav, hero CTA |
| xl | 20px | H3 / card titles (line-height 25px) |
| 2xl | 22px | H2 slide titles (line-height 28.6px) |
| 3xl | 24px | Footer CTA buttons |
| hero | 25.6px | Hero motto, uppercase, letter-spacing 4px |

## Spacing

Base unit **4px**; common values 4, 8, 12, 16, 20, 24, 28, 32, 40, 48px. Header padding is 20px, nav padding 40px 10px, buttons use generous horizontal padding (30–50px).

## Border radius

| Token | Value | Usage |
|---|---|---|
| pill | 50px | **Signature shape** — all buttons, hero motto, badges, chips (most frequent radius) |
| xl | 16px | Cards and content tiles |
| 2xl | 20px | Large panels |
| lg | 12px | Inner panels, images |
| md / sm | 8px / 6px | Small elements, inputs |
| circle | 50% | Icon buttons, carousel arrows, avatars |
| none | 0px | Search input + "Szukaj" button pair |

## Shadows

| Token | Value | Usage |
|---|---|---|
| card | `0 8px 32px rgba(0,0,0,.12)` | Default card elevation |
| elevated | `0 4px 20px rgba(0,0,0,.20)` | Glass chips, floating elements |
| soft | `0 6px 30px rgba(0,0,0,.14)` | Large panels |
| brand | `0 4px 15px rgba(128,0,0,.30)` | Maroon primary buttons |

## Components

- **Top promo bar:** maroon `#800000` background, white 17px text, letter-spacing 0.3px (e.g. "VOUCHERY SZKOLENIOWE").
- **Header:** maroon band (`rgba(128,0,0,0.92)`), 20px padding; the logo is rendered white via `filter: brightness(0) invert(1)`. Round glass search toggle (white 20% bg, 1px white-50% border).
- **Navigation:** white background; top-level links black 18px/700, sub-links 16px/500; "HOT" items in maroon.
- **Hero:** dark/photographic background, uppercase white motto pill (25.6px/800, letter-spacing 4px), search field with square maroon "Szukaj" button.
- **Buttons:**
  - Primary — maroon bg, white 16px/700 text, pill radius, `16px 30px` padding.
  - Inverse — white bg, maroon 18px/700 text, pill, `14px 40px` (CTA on dark/maroon).
  - Card — white bg, maroon 17px/600 text, pill, `12px 35px` ("Przejdź").
  - Ghost on dark — transparent, 1px white border, white 24px/600 text, pill, `14px 50px` (footer "Napisz do nas").
  - Icon — 50% circle, white bg, maroon icon, 1px `#E6E6E6` border (carousel arrows).
- **Cards:** white, 16px radius, `card` shadow; dark variant `#111827` with glass inner rows and white/85% text.
- **Badges:** pill-shaped; green on light-green for guaranteed dates, orange on cream for warnings.
- **Footer:** maroon contact section with large white ghost buttons, then a white link-grid footer.

## Logo usage

- Use [`assets/logo.svg`](../assets/logo.svg) (colored) on white or light backgrounds.
- On maroon or dark backgrounds use the same file with CSS `filter: brightness(0) invert(1)` to render it white — this is exactly how jsystems.pl does it; no separate white file exists (`logo-white.svg` returns 404).
- Keep clear space around the logo; rendered width in the header is ~144px.
- `assets/brand/jsystems.svg` is a pre-existing course copy of a similar logo file; prefer the freshly extracted `assets/logo.svg`.

## Visual style summary

JSystems presents itself as a confident, professional IT and AI training provider. A single strong maroon (`#800000`) carries the brand against white and deep navy/near-black sections, with photographic, tech-themed hero and course imagery. Rounded geometry is everywhere: pill-shaped buttons and badges and soft 16px cards with diffuse shadows. Typography is Poppins throughout, using heavy weights (700–800) for headings and uppercase, widely tracked text for slogans, which gives the site an energetic, modern-corporate tone.
