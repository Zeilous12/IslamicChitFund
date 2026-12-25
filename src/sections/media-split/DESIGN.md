# Media split — design spec

Section `media-split` of the Zippy template. Entry `MediaSplit.astro`; helper files `content.ts` (the sample copy), `Photo.astro` (the rounded photo, or a neutral slot, with the play disc) and `SectionMotion.tsx` + `use-section-motion.ts` + `motion-classes.ts` (the entrance island and its classes; `reveal.ts` ships with the kit and is not used here). Root `[data-section="zippy-media-split"]` (a `section`, optional `id` prop). Styling is Tailwind utility classes only (no custom class names, no `<style>` block); every colour, font and radius reads a theme token with the fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated.

## Structure

1. `section` (root): page background, ink text, `--font-sans`.
2. Inner grid `div`: `mx-auto w-[min(78.75rem,100%_-_3.75rem)]` (`100% - 5.25rem` from 810px), one column; from 1200px two tracks `minmax(0,1fr) 33.0625rem`, `items-start`.
3. Photo cell (entrance target, `motion.fromRight`; first in the markup so it comes first on phones, `order-2` from 1200px):
   `Photo.astro`, a `relative isolate overflow-hidden` frame with `rounded-[20px]` and a `--color-surface-2` fill:
   - the `img` (`absolute inset-0 size-full object-cover`, width 529, height 618, `loading="lazy"`), or without a photo a centred 32px image glyph;
   - when `play` is on, a centred, `aria-hidden` white 80px disc (`size-20 rounded-full`) holding a 15 x 17 accent play triangle (`ml-[0.1875rem]` to centre it optically).
4. Text cell (entrance target, `motion.fromLeft`, `order-1` from 1200px):
   - title (`h2` by default, `h3` optional), `inline-block`, one `span` per title line (`block` from 1200px);
   - paragraph `p` (omitted when `text` is empty), max width `33.875rem`;
   - `ul` of check rows (omitted when `checks` is empty), one `li` per row (`data-item="feature"`): a 34px accent disc with a white 16px check (stroke 2, `aria-hidden`) and the row text.
5. `SectionMotion` island (`client:idle`), last in the root.

## Measurements

| Element | Below 810px | 810px to 1199px | From 1200px |
| --- | --- | --- | --- |
| Inner width | `min(78.75rem, 100% - 3.75rem)` | `min(78.75rem, 100% - 5.25rem)` | same |
| Inner padding | `5rem` top, `3.75rem` bottom | `6.25rem` top and bottom | `10.3125rem` top, `9.5rem` bottom |
| Grid | one column, row gap `2.375rem` | row gap `3rem` | tracks `minmax(0,1fr) 33.0625rem`, column gap `7.4375rem` |
| Photo frame | aspect `330/355`, full width | aspect `330/355`, cell max width `33.0625rem` | aspect `529/618` (529 x 618 at 1440), no cap |
| Photo radius | `20px` | `20px` | `20px` |
| Play disc | `5rem` (80px), triangle 15 x 17 | same | same |
| Paragraph | top gap `1.75rem`, max width `33.875rem` | same | top gap `1.625rem` |
| Check list | top gap `2.5rem`, row gap `1.5rem` | same | top gap `5.8125rem`, row gap `2.125rem` |
| Check disc | `2.125rem` (34px), gap to text `0.625rem` | same | same |

At 1440px the section is 936px tall; the text column starts at x 90px and the photo at x 821px.

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Title | `--font-display` | 2.625rem; 3.875rem from 810px; 4.5rem from 1200px | 700 | 1.2 | -0.109375rem; -0.16rem; -0.1875rem |
| Paragraph | `--font-sans` | 1.125rem | 400 | 1.7 | -0.01875rem |
| Check row | `--font-sans` | 1.25rem; 1.5rem from 1200px | 600 | 1.3 | -0.026rem; -0.03125rem |

The title is filled with `linear-gradient(282deg, --color-heading-to 0%, --color-heading-from 100%)` clipped to the text (`bg-clip-text text-transparent`), set on the whole heading so the gradient runs once across all lines.

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | section background, play disc |
| `--color-ink` | `#0c1523` | check row text |
| `--color-ink-muted` | `#3b4147` | paragraph |
| `--color-ink-soft` | `#626a75` | image glyph of the empty photo slot |
| `--color-surface-2` | `#eceff3` | photo frame fill (shows while loading and as the empty slot) |
| `--color-accent` | `#4c3cff` | check discs, play triangle |
| `--color-accent-ink` | `#ffffff` | check marks |
| `--color-heading-from` / `--color-heading-to` | `#0c0f23` / `#6a6d85` | title gradient |
| `--font-display` / `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Entrance (`SectionMotion.tsx`, `client:idle`): the text cell carries `motion.fromLeft` and the photo cell `motion.fromRight` from `motion-classes.ts`. The island sets `data-enter="hidden"` (opacity 0, shifted 60px to the side), turns on `data-motion="on"` on the root and flips each cell to `"shown"` when it is 12% inside the viewport; opacity runs 0.7s and translate 0.9s on `cubic-bezier(0.22,1,0.36,1)`.
- Photo hover: the image scales to 1.03 (`group-hover/photo:scale-103`) over 700ms on the same curve; `motion-reduce:transition-none`.
- The play disc is decorative (`aria-hidden`, not focusable): there is no video.
- Without JavaScript, with `prefers-reduced-motion: reduce` and in automated browsers the island does nothing and everything shows in place.

## Assets

- One photo, passed by the page as `photo: { src, alt }` (any image URL); the template feeds a hotlinked Unsplash crop at 529 x 618 (requested at 2x), credited in the template's `PHOTO-CREDITS.md`. It is cropped with `object-cover` into the frame.
- Without `photo` the frame shows a neutral `--color-surface-2` slot with an inline SVG image glyph.
- The check marks, play triangle and glyph are inline SVG.

## Responsive

- Below 810px: photo first (aspect 330/355), then the text; 2.625rem title, 1.25rem check rows, 30px side gutters, padding `5rem` / `3.75rem`.
- From 810px: the same stack with 42px gutters, the photo capped at `33.0625rem` wide, 3.875rem title and `6.25rem` padding.
- From 1200px: two columns, text left and the 529px photo right (aspect 529/618), 4.5rem title with one line per title item, 1.5rem check rows, padding `10.3125rem` / `9.5rem`.
