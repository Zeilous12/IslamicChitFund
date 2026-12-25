# Pricing duo — design spec

Section `pricing-duo` of the Zippy template. Entry `PricingDuo.astro`; helper files `variants.ts` (heading, button and arrow class strings), `content.ts` (sample heading, text and plans) and the entrance kit `SectionMotion.tsx` + `use-section-motion.ts` + `motion-classes.ts` (`reveal.ts` ships with the kit and is not used here). Root `[data-section="zippy-pricing-duo"]` (a `section`, optional `id` prop). Styling is Tailwind utility classes only (no custom class names, no `<style>` block); every colour, font and radius reads a theme token with the fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated.

## Structure

1. `section` (root): grey band `--color-surface`, ink text, `--font-sans`.
2. Inner `div` grid: page width `w-[min(78.75rem,100%_-_3.75rem)]` (`100% - 5.25rem` from 810px).
3. Head `div` (entrance target): heading (`h2` by default, `headingLevel`; one `span` per line, block from 1200px) with the gradient text fill, then the optional text `p`.
4. Plans `ul`, one `li` per plan (`data-item="plan"`, entrance target, `data-stagger="plans"`): plan name (`h3`), price `p`, description `p`, button `a` with an arrow SVG, optional features title `p`, features `ul`.
5. `SectionMotion` island (`client:idle`), last in the root.

## Measurements

| Element | Below 810px | 810px to 1199px | From 1200px |
| --- | --- | --- | --- |
| Inner padding | `3.75rem` top and bottom | `6.25rem` | `8.5rem` |
| Inner grid | one column, gap `2.5rem` | one column, gap `3.125rem` | columns `30.6875rem 42.5rem`, `justify-content: space-between`, gap `1.5rem` |
| Head | centred | centred | left aligned |
| Text | max width `43.6875rem`, top gap `0.625rem`, centred | same | left (`mx-0`) |
| Plans list | one column, gap `1.5rem` | 2 columns, max width `47rem`, centred | 2 columns filling `42.5rem` |
| Plan card | radius `0.9375rem`, padding `1.875rem 1.875rem 1.8125rem`, white | same | same (328px wide at 1440px) |
| Name to price | `0.6875rem` | | |
| Price to description | `0.9375rem` | | |
| Button | min height `4rem`, padding `0 1.5rem`, gap `0.6875rem`, top gap `1.5625rem`, radius `--radius-button` | | |
| Features title top gap | `1.625rem` | | |
| Features list | top gap `1.125rem`, row gap `0.625rem` | | |

At 1440px the band is 849px tall and the cards sit at x 670 and 1022.

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Heading | `--font-display` | 2.625rem; 3.875rem from 810px; 4.5rem from 1200px | 700 | 1.2 | -0.109375rem; -0.16rem; -0.1875rem |
| Text | `--font-sans` | 1.125rem | 400 | 1.7 | -0.01875rem |
| Plan name | `--font-sans` | 1rem | 600 | 1.6 | -0.01875rem |
| Price | `--font-display` | 3.5rem | 600 | 1.1 | -0.15625rem |
| Description | `--font-sans` | 1rem | 400 | 1.6 | -0.01875rem |
| Button | `--font-sans` | 1rem | 600 | 1.6 | -0.01875rem |
| Features title | `--font-sans` | 1rem | 600 | 1.6 | -0.01875rem |
| Feature | `--font-sans` | 1rem | 400 | 1.6 | -0.01875rem |

The heading fill is `linear-gradient(282deg, var(--color-heading-to) 0%, var(--color-heading-from) 100%)` clipped to the text.

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-surface` | `#f5f7f9` | band background |
| `--color-bg` | `#ffffff` | plan cards |
| `--color-ink` | `#0c1523` | name, price, features title |
| `--color-ink-muted` | `#3b4147` | text, descriptions, features |
| `--color-heading-from` / `--color-heading-to` | `#0c0f23` / `#6a6d85` | heading gradient |
| `--color-accent` | `#4c3cff` | button fill (88% mixed with black on hover), focus outline |
| `--color-accent-ink` | `#ffffff` | button text |
| `--radius-button` | `12px` | button |
| `--font-display` / `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Button hover: background `color-mix(in srgb, accent 88%, #000000)`, lifts `translateY(-2px)`, the arrow moves `translateX(3px)`; transitions 0.2s. `motion-reduce` keeps both still.
- Button focus-visible: 2px accent outline, offset 3px.
- Entrance (`SectionMotion.tsx`, `client:idle`): the head and each card carry `motion.rise`: hidden state opacity 0 and `translate-y-[60px]`, shown when 12% inside the viewport; opacity 0.7s, translate 0.9s, `cubic-bezier(0.22,1,0.36,1)`, the cards 90ms apart.
- Without JavaScript, with reduced motion and in automated browsers everything shows in place.
- The cards are set apart by tone only (white on grey); no border, no shadow.

## Assets

No image files: the arrow is an inline 16 × 16 SVG.

## Responsive

- Below 810px: centred heading and text, cards stacked full width, 30px gutters, `3.75rem` padding.
- From 810px: cards side by side in a centred `47rem` column, 42px gutters, `6.25rem` padding, 3.875rem heading.
- From 1200px: heading and text in a left `30.6875rem` column with the two cards on the right (`42.5rem`), `8.5rem` padding, 4.5rem heading with one line per item.
