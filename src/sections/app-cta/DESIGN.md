# App CTA — design spec

Section `app-cta` of the Zippy template. Entry `AppCta.astro`; helper files `StoreButton.astro` (one store button with its glyph), `content.ts` (sample heading, text, stores and rating) and the entrance kit `SectionMotion.tsx` + `use-section-motion.ts` + `motion-classes.ts` (`reveal.ts` ships with the kit and is not used here). Root `[data-section="zippy-app-cta"]` (a `section`, optional `id` prop). Styling is Tailwind utility classes only (no custom class names, no `<style>` block); every colour, font and radius reads a theme token with the fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated.

## Structure

1. `section` (root): grid, `overflow-hidden`, accent background, white text, `--font-sans`.
2. Text half `div`: padding (left padding lines the content up with the 1260px page column), holding one entrance block (`motion.fromLeft`):
   - heading (`h2` by default; one `span` per line, block from 810px) with a light gradient text fill;
   - text `p`;
   - stores `ul`, one `li` per `StoreButton` (`a` with an SVG glyph, kicker and name);
   - rating `div`: title `p`, then a row `p` with five star SVGs (`role="img"`, labelled "N out of 5 stars"), the score, a 6px dot and the review count.
3. Photo half `div` (`motion.fade`, hidden below 810px): the photo `img` absolutely filling it, or a neutral slot.
4. `SectionMotion` island (`client:idle`), last in the root.

## Measurements

| Element | Below 810px | 810px to 1199px | From 1200px |
| --- | --- | --- | --- |
| Grid columns | one (photo hidden) | `1fr 41.5%` | `1fr 49%` |
| Text half padding | `3.75rem 1.875rem 3.8125rem` | top and bottom `8.3125rem`, right `2.5rem`, left `max(2.625rem, 50vw - 39.375rem)` | same |
| Text block | max width `39.8125rem`, centred | left aligned | left aligned |
| Heading to text | `0.625rem` | | |
| Text to stores | `2rem` | `3.625rem` | |
| Stores row | flex wrap, gap `1.25rem`, centred | left, `0.4375rem` left inset | |
| Store button | `9.6875rem` × `3.625rem`, padding `0 0.875rem`, gap `0.625rem`, radius `0.5rem` | `11.3125rem` wide, padding `0 1rem` | |
| Store glyph | `1.5rem` | `1.75rem` | |
| Stores to rating | `2.4375rem` | `3.6875rem` | |
| Rating title to stars | `0.5625rem` | `0.625rem` | |
| Stars row | gap `0.6875rem`; stars 16 × 15, gap `0.375rem`; dot `0.375rem` | | |
| Photo | absolute, `object-cover`, fills the half | | 706 × 752 at 1440px |

At 1440px the section is 752px tall and the photo starts at x 734.

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Heading | `--font-display` | 2.625rem; 3.875rem from 810px; 4.5rem from 1200px | 700 | 1.2 | -0.109375rem; -0.16rem; -0.1875rem |
| Text | `--font-sans` | 1.125rem | 400 | 1.7 | -0.01875rem |
| Store kicker | `--font-sans` | 0.5rem; 0.5625rem from 810px | 500 | 1.2 | 0.08em; 0.12em from 810px, uppercase |
| Store name | `--font-sans` | 1.1875rem; 1.375rem from 810px | 500 | 1.15 | -0.02em |
| Rating title | `--font-sans` | 1.125rem | 600 | 1.7 | -0.01875rem |
| Score, reviews | `--font-sans` | 1rem | 400 | 1.6 | inherited |

The heading fill is `linear-gradient(282deg, color-mix(in srgb, accent-ink 78%, accent) 0%, color-mix(in srgb, accent-ink 90%, accent) 100%)` clipped to the text: a pale lavender to near-white wash.

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-accent` | `#4c3cff` | section background; mixed into the heading fill and empty stars |
| `--color-accent-ink` | `#ffffff` | text, rating dot, store text and glyphs, focus outline |
| `--color-ink-strong` | `#070b18` | store buttons; cut-out tick in the bag glyph |
| `--color-ink` | `#0c1523` | store button hover |
| `--color-star` | `#f5a524` | filled stars |
| `--color-surface-2` | `#eceff3` | empty photo slot |
| `--color-ink-soft` | `#626a75` | glyph in the empty photo slot |
| `--font-display` / `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Store button hover: background `--color-ink`, lifts `translateY(-2px)` over 0.2s (`motion-reduce` keeps it still); focus-visible: 2px white outline, offset 3px.
- Entrance (`SectionMotion.tsx`, `client:idle`): the text block uses `motion.fromLeft` (opacity 0 and `-translate-x-[60px]` while hidden) and the photo half `motion.fade`; each shows when 12% inside the viewport; opacity 0.7s, translate 0.9s, `cubic-bezier(0.22,1,0.36,1)`.
- Without JavaScript, with reduced motion and in automated browsers everything shows in place.

## Assets

- Photo: optional `photo: { src, alt }`, rendered with `width="706" height="752"`, `loading="lazy"`, `decoding="async"`, `object-cover` filling the right half. The template passes a free Unsplash photo (`url('phoneWall', 706, 752)`, a 1412 × 1504 crop of a phone against a coloured wall). Without a photo a `--color-surface-2` slot with a 32px image glyph fills the half.
- Store glyphs are original inline SVGs (a download arrow in a ring, a shopping bag with a tick); stars are inline SVG.

## Responsive

- Below 810px: one centred column, photo hidden, 155px store buttons, 2.625rem heading.
- From 810px: two columns (`1fr 41.5%`), text left aligned on the page column, photo filling the right column, 3.875rem heading.
- From 1200px: columns `1fr 49%`, 4.5rem heading.
