# Testimonial trio — design spec

Section `testimonial-trio` of the Zippy template. Entry `TestimonialTrio.astro`; helper files `content.ts` (sample heading and quotes) and the entrance kit `SectionMotion.tsx` + `use-section-motion.ts` + `motion-classes.ts` (`reveal.ts` ships with the kit and is not used here). Root `[data-section="zippy-testimonial-trio"]` (a `section`, optional `id` prop). Styling is Tailwind utility classes only (no custom class names, no `<style>` block); every colour, font and radius reads a theme token with the fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated.

## Structure

1. `section` (root): white background, ink text, `--font-sans`.
2. Inner `div`: page width `w-[min(78.75rem,100%_-_3.75rem)]` (`100% - 5.25rem` from 810px).
3. Heading (`h2` by default, `headingLevel`; entrance target): centred, `w-fit`, one `span` per line (block from 810px), gradient text fill.
4. `ul` grid of cards (`items-center`, so a longer quote grows its card both ways), one `li` per quote (`data-item="testimonial"`, entrance target, `data-stagger="testimonials"`). Each holds a `figure`: avatar `img` (or a neutral slot `span` with a person glyph), `blockquote` with the quote `p` wrapped in curly quotes, `figcaption` with the name and role.
5. `SectionMotion` island (`client:idle`), last in the root.

The card at index `highlight` (default 1, the middle one) gets the `--color-surface` tone; the others are white like the page.

## Measurements

| Element | Below 810px | From 810px | From 1200px |
| --- | --- | --- | --- |
| Inner padding | `3.75rem` top, `5.0625rem` bottom | `6.625rem` top, `6.1875rem` bottom | same |
| Heading to cards | `2.5rem` | `5.8125rem` | same |
| Card grid | one column, gap `1.875rem` | 3 columns, gap `1.25rem` | gap `2.90625rem` |
| Card | padding `2.5rem 1.375rem`, radius `--radius-card` | bottom padding `1.875rem` | 389px wide at 1440px |
| Avatar | `5.625rem` circle, `object-cover`, centred | | |
| Avatar to quote | `1.75rem` | | |
| Quote to name | `1.8125rem` | | |
| Name to role | `0.3125rem` | | |

At 1440px the section is 807px tall: side cards 393px, the five-line middle card 423px.

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Heading | `--font-display` | 2.625rem; 3.875rem from 810px; 4.5rem from 1200px | 700 | 1.2 | -0.109375rem; -0.16rem; -0.1875rem |
| Quote | `--font-sans` | 1.125rem | 500 | 1.7 | -0.01875rem |
| Name | `--font-sans` | 1.125rem | 600 | 1.5 | -0.01875rem |
| Role | `--font-sans` | 0.875rem | 400 | 1.6 | -0.01875rem |

The heading fill is `linear-gradient(282deg, var(--color-heading-to) 0%, var(--color-heading-from) 100%)` clipped to the text.

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | section and plain cards |
| `--color-surface` | `#f5f7f9` | highlighted card |
| `--color-surface-2` | `#eceff3` | empty avatar slot |
| `--color-ink` | `#0c1523` | quote and name |
| `--color-ink-muted` | `#3b4147` | role |
| `--color-ink-soft` | `#626a75` | glyph in the empty avatar slot |
| `--color-heading-from` / `--color-heading-to` | `#0c0f23` / `#6a6d85` | heading gradient |
| `--radius-card` | `10px` | cards |
| `--font-display` / `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Entrance (`SectionMotion.tsx`, `client:idle`): the heading and each card carry `motion.rise`: hidden state opacity 0 and `translate-y-[60px]`, shown when 12% inside the viewport; opacity 0.7s, translate 0.9s, `cubic-bezier(0.22,1,0.36,1)`, the cards 90ms apart.
- Without JavaScript, with reduced motion and in automated browsers everything shows in place.
- No hover states. The highlighted card is set apart by tone instead of a shadow.

## Assets

- Avatars: optional `avatar: { src, alt }` per quote, drawn 90 × 90 (`width`/`height` 90, `loading="lazy"`, `decoding="async"`, `object-cover`). The template passes square face crops of free Unsplash photos (`face(key, 90)` from its photo list, 180px files for sharp screens). Without a photo a `--color-surface-2` circle with a 28px person glyph shows.

## Responsive

- Below 810px: one column of cards, `2.5rem` under the 2.625rem heading, 30px gutters.
- From 810px: three columns centred on each other, heading 3.875rem with one line per item, 42px gutters.
- From 1200px: column gap `2.90625rem`, 4.5rem heading.
