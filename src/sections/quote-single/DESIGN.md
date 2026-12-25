# Quote single — design spec

Section `quote-single` of the Zippy template. Entry `QuoteSingle.astro`; helper files `content.ts` (sample quote, name and role) and the entrance kit `SectionMotion.tsx` + `use-section-motion.ts` + `motion-classes.ts` (`reveal.ts` ships with the kit and is not used here). Root `[data-section="zippy-quote-single"]` (a `section`, optional `id` prop). Styling is Tailwind utility classes only (no custom class names, no `<style>` block); every colour and font reads a theme token with the fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated.

## Structure

1. `section` (root): white background, ink text, `--font-sans`.
2. `figure`: centred column `w-[min(58.125rem,100%_-_3.75rem)]` (`100% - 5.25rem` from 810px), no top padding.
3. `blockquote` (entrance target) with the quote `p`, wrapped in curly quotation marks, centred.
4. `figcaption` (entrance target): a centred flex row with the avatar `img` (or a neutral slot `span` with a person glyph) and a text block holding the name and the role lines (one `span` per line).
5. `SectionMotion` island (`client:idle`), last in the root.

The section has no top padding on purpose: it reads as the close of the section above it.

## Measurements

| Element | Below 810px | From 810px |
| --- | --- | --- |
| Column width | `min(58.125rem, 100% - 3.75rem)` | `min(58.125rem, 100% - 5.25rem)` |
| Bottom padding | `3.6875rem` | `8.125rem` |
| Quote to person | `2.375rem` | same |
| Person row | flex, centred, gap `1.4375rem` | same |
| Avatar | `6.25rem` circle, `object-cover` | same |
| Name to role | `0.25rem` | same |

At 1440px the quote is 930px wide and runs three lines.

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Quote | `--font-sans` | 1.25rem; 1.5rem from 810px | 600 | 1.3 | -0.026rem; -0.03125rem from 810px |
| Name | `--font-sans` | 1.25rem | 600 | 1.7 | -0.01875rem |
| Role | `--font-sans` | 1rem | 400 | 1.6 | -0.01875rem |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | section background |
| `--color-ink` | `#0c1523` | quote and name |
| `--color-ink-muted` | `#3b4147` | role |
| `--color-surface-2` | `#eceff3` | empty avatar slot |
| `--color-ink-soft` | `#626a75` | glyph in the empty avatar slot |
| `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | all text |

## States and motion

- Entrance (`SectionMotion.tsx`, `client:idle`): the quote and the person row carry `motion.rise` in one stagger group (`data-stagger="quote"`): hidden state opacity 0 and `translate-y-[60px]`, shown when 12% inside the viewport; opacity 0.7s, translate 0.9s, `cubic-bezier(0.22,1,0.36,1)`, the person row 90ms after the quote.
- Without JavaScript, with reduced motion and in automated browsers both show in place.
- No hover or focus states (nothing is interactive).

## Assets

- Avatar: optional `avatar: { src, alt }`, drawn 100 × 100 (`width`/`height` 100, `loading="lazy"`, `decoding="async"`, `object-cover`, round). The template passes a square face crop of a free Unsplash photo (`face(key, 100)`, a 200px file for sharp screens). Without a photo a `--color-surface-2` circle with a 30px person glyph shows.

## Responsive

- Below 810px: 1.25rem quote, 30px gutters, `3.6875rem` bottom padding.
- From 810px: 1.5rem quote in a column up to `58.125rem`, 42px gutters, `8.125rem` bottom padding.
