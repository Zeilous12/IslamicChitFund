# Stats band — design spec

Section `stats-band` of the Zippy template. Entry `StatsBand.astro`; helper files `content.ts` (the sample figures), `SectionMotion.tsx` + `use-section-motion.ts` + `motion-classes.ts` (the entrance island and its classes; `reveal.ts` ships with the kit and is not used here) and `CountUp.tsx` + `use-count-up.ts` (the count-up island). Root `[data-section="zippy-stats-band"]` (a `section`, optional `id` prop). Styling is Tailwind utility classes only (no custom class names, no `<style>` block); every colour and font reads a theme token with the fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated. The section places no images.

## Structure

1. `section` (root): accent background, white text, `--font-sans`.
2. Inner `div`: `mx-auto w-[min(78.75rem,100%_-_3.75rem)]` (`w-[min(78.75rem,100%_-_5.25rem)]` from 810px).
3. Optional visually hidden `h2` (`srTitle`, default "Zippy in numbers").
4. `ul` of figures, one `li` per stat (`data-item="stat"`, entrance target `data-enter`, `data-stagger="stats"`):
   - figure `p`: an `aria-hidden` `span` holding the counted text (`data-count` when `countUp` is on) and an `sr-only` `span` with the final figure for screen readers;
   - caption `p`.
5. `CountUp` island (`client:idle`, only when `countUp`), then the `SectionMotion` island (`client:idle`), last in the root.

## Measurements

| Element | Below 810px | 810px to 1199px | From 1200px |
| --- | --- | --- | --- |
| Inner width | `min(78.75rem, 100% - 3.75rem)` | `min(78.75rem, 100% - 5.25rem)` | same |
| Inner padding | `3.75rem` top and bottom | `7rem` top, `6.75rem` bottom | same |
| Figures list | flex column, centred, gap `1.8rem`, text centred | grid `repeat(3, 14rem)`, centred, column gap `1rem`, text left | column gap `13.40625rem` |
| Caption top gap | `0.6875rem` | `0.625rem` | `0.625rem` |

At 1440px the three 14rem columns start at x 169.5px with a 438.5px pitch; the band is 347px tall.

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Figure | `--font-display` | 2.625rem; 3.875rem from 810px; 4.5rem from 1200px | 700 | 1.2 | -0.109375rem; -0.16rem; -0.1875rem |
| Caption | `--font-sans` | 1.125rem | 400 | 1.7 | -0.01875rem |

Figures use `tabular-nums` so the digits keep their width while counting.

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-accent` | `#4c3cff` | band background; mixed 8% into the caption colour |
| `--color-accent-ink` | `#ffffff` | figures; caption at 92% over the accent |
| `--font-display` | `ui-sans-serif, system-ui, sans-serif` | figures |
| `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | section text |

## States and motion

- Entrance (`SectionMotion.tsx`, `client:idle`): each `li` carries `motion.rise` from `motion-classes.ts`. The island sets `data-enter="hidden"` (opacity 0, `translate-y-[60px]`), turns on `data-motion="on"` on the root and flips each item to `"shown"` when it is 12% inside the viewport; opacity runs 0.7s and translate 0.9s on `cubic-bezier(0.22,1,0.36,1)`, 90ms apart per item (`--reveal-index`).
- Count-up (`CountUp.tsx` + `use-count-up.ts`, `client:idle`): each `[data-count]` span is split into prefix, number and suffix; when it is 20% inside the viewport (`rootMargin: 0px 0px -20% 0px`) its text counts from 0 to the number over 1600ms with an ease-out cubic curve, keeping decimals and thousands separators, and ends on the exact server text.
- Without JavaScript, with `prefers-reduced-motion: reduce` and in automated browsers both islands do nothing: the server HTML already shows the final figures in place.
- No hover states (nothing in the band is interactive).

## Assets

No image files: the band is a flat colour with text.

## Responsive

- Below 810px: figures stack in one centred column, 2.625rem figures, `3.75rem` vertical padding, 30px side gutters.
- From 810px: one row of three 14rem columns centred with a `1rem` gap, 3.875rem figures, padding `7rem` / `6.75rem`, 42px side gutters.
- From 1200px: column gap `13.40625rem`, 4.5rem figures.
