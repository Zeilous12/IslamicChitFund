# Page heading — design spec

Section `page-heading` of the Zippy template. Entry `PageHeading.astro`; helper files `variants.ts` (alignment, text width, top and bottom padding maps), `content.ts` (sample title and text) and the motion kit `SectionMotion.tsx`, `use-section-motion.ts`, `motion-classes.ts`, `reveal.ts`. Root `[data-section="zippy-page-heading"]` (a `section`, optional `id`). It is the first section of an inner page and starts at y = 0 under the absolute site header, so its top padding includes the header height. Styling is Tailwind utility classes only (no custom class names, no `<style>` block); every colour and font reads a theme token with the fallback listed below. Sizes are in rem (1rem = 16px).

## Structure

1. `section` (root): page background, ink text, top padding from `tops` (`left`, `center`, or `note` when a note line is set), bottom padding from `bottoms[space]`.
2. Inner `div`: `mx-auto w-[min(78.75rem,100%_-_3.75rem)]`, `text-left` or `text-center` from `aligns[align]`.
3. Optional note `p` (for example a last-updated date), shown when `note` is not empty.
4. Title wrapper `div` (entrance target) holding the title (`h1` by default, `h2` optional): `inline-block`, gradient fill clipped to the text; one `span` per line of `title`, `display: block` from 810px. With `align="left"` the title is capped at `52.75rem`.
5. Optional text `p` (hidden when `text` is empty), width from `textWidths[align]`.
6. `SectionMotion` island (`client:load`) as the last child.

## Measurements

| Element | Value |
| --- | --- |
| Container | `min(78.75rem, 100% - 3.75rem)`, centred |
| Top padding (below 810px) | `6.25rem` |
| Top padding (810–1199px) | `8.75rem` |
| Top padding (from 1200px) | `10.0625rem` left, `10.75rem` centred, `10.5rem` with a note |
| Bottom padding (below 810px) | `3.75rem` |
| Bottom padding (from 810px) | `sm` `4.4375rem`, `md` `5.6875rem`, `lg` `7.125rem` (default), `xl` `9.25rem` |
| Note line | bottom margin `1.5rem` |
| Title | `padding-bottom: 0.06em` (keeps descenders inside the clipped gradient); max width `52.75rem` when left aligned |
| Text | top margin `1.125rem`; max width `46.5rem` left, `41.75rem` centred (`mx-auto`) |

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Note | `--font-sans` | 1rem | 400 | 1.6 | -0.01875rem |
| Title | `--font-display` | 3.25rem; 4.5rem from 810px; 5rem from 1200px | 700 | 1.06 | -0.05em |
| Text | `--font-sans` | 1.125rem | 400 | 1.7 | -0.01875rem |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | section background |
| `--color-ink` | `#0c1523` | base text colour |
| `--color-ink-muted` | `#3b4147` | note and text |
| `--color-heading-from` | `#0c0f23` | title gradient, dark end (100%) |
| `--color-heading-to` | `#6a6d85` | title gradient, slate end (0%) |
| `--font-sans` / `--font-display` | `ui-sans-serif, system-ui, sans-serif` | see Type |

The title fill is `linear-gradient(282deg, var(--color-heading-to) 0%, var(--color-heading-from) 100%)` with `bg-clip-text text-transparent`.

## States and motion

- Entrance on load (`SectionMotion.tsx` + `use-section-motion.ts`, `client:load`): the note, the title wrapper and the text carry `data-enter`, `data-stagger="heading"` and `motion.rise` from `motion-classes.ts`. The island sets `data-enter="hidden"` (opacity 0, `translate-y-[60px]`), switches `data-motion="on"` on the root and flips each target to `shown` when it is 12% inside the viewport; opacity eases over 0.7s and translate over 0.9s with `cubic-bezier(0.22, 1, 0.36, 1)`, 90ms apart.
- Without JavaScript, with `prefers-reduced-motion: reduce` and in automated browsers the island does nothing and everything shows in place.
- No interactive elements.

## Assets

- No image files.

## Responsive

- Below 810px: title 3.25rem, lines run together and wrap; top padding `6.25rem`, bottom `3.75rem`.
- From 810px: title 4.5rem with each line on its own row; top padding `8.75rem`; bottom padding from `space`.
- From 1200px: title 5rem; top padding per layout (`10.0625rem` / `10.75rem` / `10.5rem`).
- Side gutters are `1.875rem` each side up to the `78.75rem` width cap.
