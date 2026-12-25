# CTA band — design spec

Section `cta-band` of the Zippy template. Entry `CtaBand.astro`; helper files `content.ts` (the sample copy), `variants.ts` (the two spacing presets, `space`: `tight` by default, `roomy`) and `SectionMotion.tsx` + `use-section-motion.ts` + `motion-classes.ts` (the entrance island and its classes; `reveal.ts` ships with the kit and is not used here). Root `[data-section="zippy-cta-band"]` (a `section`, optional `id` prop). Styling is Tailwind utility classes only (no custom class names, no `<style>` block); every colour, font and radius reads a theme token with the fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated. The section places no images.

## Structure

1. `section` (root): accent background, white text, `--font-sans`.
2. Inner `div`: `mx-auto flex flex-col items-center text-center`, width `min(78.75rem, 100% - 3.75rem)` (`100% - 5.25rem` from 810px).
3. Title wrapper `div` (entrance target, `data-stagger="cta"`) holding the title (`h2` by default, `h3` optional), `inline-block`, one `span` per title line (`block` from 810px).
4. Paragraph `p` (entrance target; omitted when `text` is empty).
5. Button group `div` (entrance target; omitted when `cta` is `null`): flex column, centred:
   - the link button: ink fill, white label and a 16px arrow (inline SVG, `aria-hidden`);
   - the note `p` (omitted when `note` is empty).
6. `SectionMotion` island (`client:idle`), last in the root.

## Measurements

| Element | Below 810px (both presets) | From 810px, `tight` | From 810px, `roomy` |
| --- | --- | --- | --- |
| Inner width | `min(78.75rem, 100% - 3.75rem)` | `min(78.75rem, 100% - 5.25rem)` | same |
| Inner padding | `3.625rem` top, `3.75rem` bottom | `6.25rem` top, `7.5rem` bottom | `8.25rem` top, `7.5rem` bottom |
| Paragraph | top gap `1.75rem`, max width `18.5625rem` | top gap `1.25rem`, max width `50.625rem` | top gap `1.5625rem`, max width `46.25rem` |
| Button group | top gap `2.5rem` | top gap `2rem` | top gap `2.3125rem` |
| Button | min height `3.5rem`, padding `0 1.125rem`, gap `0.625rem`, radius `--radius-button` | min height `4rem`, padding `0 1.5rem` | same |
| Note | top gap `1rem` | same | same |

At 1440px the `tight` band is 530px tall and the `roomy` band about 570px.

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Title | `--font-display` | 2.625rem; 3.875rem from 810px; 4.5rem from 1200px | 700 | 1.2 | -0.109375rem; -0.16rem; -0.1875rem |
| Paragraph | `--font-sans` | 1.25rem | 400 | 1.7 | -0.01875rem |
| Button | `--font-sans` | 1rem | 600 | 1.6 | -0.01875rem |
| Note | `--font-sans` | 0.875rem | 400 | 1.6 | -0.01875rem |

The title is filled with `linear-gradient(173deg, #d1d8e1 0%, --color-accent-ink 100%)` clipped to the text (`bg-clip-text text-transparent`), a pale grey-to-white sheen on the purple.

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-accent` | `#4c3cff` | band background |
| `--color-accent-ink` | `#ffffff` | section text, button label, title gradient end, button focus outline |
| `--color-surface` | `#f5f7f9` | paragraph |
| `--color-line` | `#e6e9ee` | note (5:1 on the accent) |
| `--color-ink` | `#0c1523` | button fill |
| `--color-ink-strong` | `#070b18` | button fill on hover |
| `--radius-button` | `12px` | button corners |
| `--font-display` / `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Entrance (`SectionMotion.tsx`, `client:idle`): the title wrapper, the paragraph and the button group carry `motion.rise` and `data-stagger="cta"`. The island sets `data-enter="hidden"` (opacity 0, `translate-y-[60px]`), turns on `data-motion="on"` on the root and flips each to `"shown"` when it is 12% inside the viewport; opacity 0.7s and translate 0.9s on `cubic-bezier(0.22,1,0.36,1)`, 90ms apart.
- Button hover: lifts 2px (`hover:-translate-y-[2px]`) and darkens to `--color-ink-strong`; its arrow moves 3px right (`group-hover/cta:translate-x-[3px]`); both over 300ms on `cubic-bezier(0.22,1,0.36,1)`. `motion-reduce:` removes the transitions and the lift.
- Button focus-visible: `outline-2 outline-offset-3` in `--color-accent-ink`.
- Without JavaScript, with `prefers-reduced-motion: reduce` and in automated browsers the island does nothing and everything shows in place.

## Assets

No image files: the band is a flat colour with text; the arrow is inline SVG.

## Responsive

- Below 810px: 30px side gutters, 2.625rem title, paragraph capped at `18.5625rem` (about six lines), button 56px tall, padding `3.625rem` / `3.75rem`.
- From 810px: 42px gutters, 3.875rem title with one line per title item, paragraph up to `50.625rem` (`tight`) or `46.25rem` (`roomy`), two lines at 1440, button 64px tall, padding `6.25rem` / `7.5rem` (`tight`) or `8.25rem` / `7.5rem` (`roomy`).
- From 1200px: 4.5rem title.
