# Split hero — design spec

Section `hero-split` of the Zippy template. Entry `HeroSplit.astro`; helper files `content.ts` (types and the sample copy), `variants.ts` (literal class strings: heading, paragraph, button, arrow), `mockups/AnalyticsDash.astro` (the HTML/SVG analytics dashboard), `mockups/Avatar.astro`, and the motion kit `SectionMotion.tsx`, `use-section-motion.ts`, `motion-classes.ts`, `reveal.ts`. Root `[data-section="zippy-hero-split"]` (a `section`, optional `id` and `class`). Styling is Tailwind utility classes only; every colour, font and radius reads a theme token with the fallback listed below. Sizes are in rem (1rem = 16px) unless given in px. The site header is laid over the top of the page, so the section starts at the top and its top padding includes the header height. No shadows and no borders.

## Structure

1. `section` root: white (`--color-bg`), `overflow-hidden`.
2. Inner grid `mx-auto w-[min(78.75rem,100%_-_3.75rem)] gap-10`; from 1200px columns `minmax(0,479px) 655px`, `items-center`, `justify-between`.
3. Dashboard column (first in the markup, `aria-hidden="true"`, `data-enter`, `order-2` from 1200px): a centring flex box, a `w-max` box carrying the zoom, and `AnalyticsDash`:
   - 655 × 485 tablet frame: `--color-ink` surface, radius 26px, padding 12px top and 10px elsewhere (a frame made of padding, not a border); screen radius 16px on `--color-hero`.
   - Sidebar 96px wide, white: brand glyph and `brand` name, eight nav rows (the first highlighted in `--color-accent-soft` with accent text, a "49" badge on Messages), the signed-in user (20px avatar, "Adrian Moss", "Account") at the bottom.
   - Main area (padding 14px top, 12px left, 9px right): "Dashboard" and two date chips; four 51px KPI tiles in a 4-column grid, gap 14px, each with a 26px tinted icon circle; a 310px + rest row of 179px cards (Reports line chart with grid lines, a soft area fill, five ring dots, a dashed marker and an ink "Sale 2,678" tooltip; Analytics donut in accent, star and danger with "80%"); a row of 148px cards (Recent Orders table of four rows with accent order pills; Top Selling with two products).
4. Copy column (`min-w-0`, centred, left-aligned from 1200px): the title (`h1` default, `h2` via `headingLevel`; each `title` item is one desktop line, joined by a `br` hidden below 1200px), the optional paragraph and an optional button (`cta`) with an arrow.
5. `<SectionMotion client:load />` as the last child.

## Measurements

| Element | Value |
| --- | --- |
| Section padding | top `5rem` (phones), `7.5rem` from 810px, `12.1875rem` from 1200px; bottom `3.75rem`, `2.5rem` from 1200px |
| Container | `w-[min(78.75rem,100%_-_3.75rem)]`, gap `2.5rem` |
| Columns (from 1200px) | `minmax(0,479px) 655px`, centred vertically |
| Dashboard zoom | `0.328` below 480px, `0.5` from 480px, `1` from 810px |
| Paragraph | max width `29.9375rem`, top gap `0.875rem` (`1.5625rem` from 1200px) |
| Button | top gap `1.875rem` (`2.3125rem` from 1200px); height `3.5rem` (`4rem` from 810px); padding-inline `1.125rem` (`1.5rem`); gap `0.625rem`; radius `--radius-button` |

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Title | `--font-display` | 2.625rem; 3.75rem from 810px; 5rem from 1200px | 700 | 1.2; 1.06 from 1200px | -0.109375rem; -0.1875rem from 810px; -0.25rem from 1200px |
| Paragraph | `--font-sans` | 1.125rem | 400 | 1.7 | -0.01875rem |
| Button | `--font-sans` | 1rem | 600 | 1.6 | -0.01875rem |
| Dashboard text | `--font-sans` | 6px to 13px, set per element | 400 to 700 | per element | per element |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | section, sidebar, dashboard cards |
| `--color-hero` | `#f3f7fa` | dashboard screen |
| `--color-surface-2` | `#eceff3` | product thumbnails, neutral avatar |
| `--color-line` | `#e6e9ee` | chart grid lines |
| `--color-ink` | `#0c1523` | text, tablet frame, tooltip |
| `--color-ink-muted` | `#3b4147` | paragraph |
| `--color-ink-soft` | `#626a75` | captions and nav in the dashboard |
| `--color-accent` | `#4c3cff` | button, chart line, donut, nav highlight |
| `--color-accent-ink` | `#ffffff` | button text, tooltip text |
| `--color-accent-soft` | `#edebff` | highlights, order pills, KPI icon tints |
| `--color-star` | `#f5a524` | donut segment, stars, KPI tint |
| `--color-danger` | `#d14343` | donut segment, badge, KPI tint |
| `--color-heading-from` / `--color-heading-to` | `#0c0f23` / `#6a6d85` | title gradient (282deg) |
| `--radius-button` | `12px` | button |
| `--font-display` / `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | title / everything else |

## States and motion

- Entrance on load (`SectionMotion.tsx`, hydrated `client:load`, classes from `motion-classes.ts`): the title, paragraph and button rise from 60px lower one after another (`data-stagger="copy"`, 90ms steps); the dashboard slides in from 60px to the right (`motion.fromRight`). Opacity 0.7s, translate 0.9s, `cubic-bezier(0.22,1,0.36,1)`. Without scripts and with reduced motion everything shows in place.
- Button: hover lifts 2px and darkens the accent 12% toward black, the arrow moves 4px right; 200ms ease-out; focus-visible 2px accent outline, offset 3px; reduced motion keeps it still.
- Optional parts render only when set: paragraph (`text`), button (`cta` not `null`).

## Assets

- No image files: the dashboard is HTML/CSS/SVG.
- `avatar` (URL) fills the 20px round avatar of the signed-in user (`object-fit: cover`, `loading="lazy"`, empty alt; the dashboard is decorative). Without it a neutral grey circle is drawn. The template passes a face crop of a hotlinked Unsplash photo from `src/data/photos.ts`.

## Responsive

- Below 810px: one column, dashboard on top (zoom 0.328, 0.5 from 480px), copy centred, title 2.625rem.
- From 810px: dashboard at full size, title 3.75rem, button 4rem tall, top padding 7.5rem.
- From 1200px: two columns, copy left-aligned and vertically centred against the dashboard, title 5rem, top padding 12.1875rem.
