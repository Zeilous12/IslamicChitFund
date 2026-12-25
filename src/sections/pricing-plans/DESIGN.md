# Pricing plans — design spec

Section `pricing-plans` of the Zippy template. Entry `PricingPlans.astro`; helper files `content.ts` (the sample plans), `PlanCard.astro` (one card), `variants.ts` (the plain and featured card tones) and `SectionMotion.tsx` + `use-section-motion.ts` + `motion-classes.ts` (the entrance island and its classes; `reveal.ts` ships with the kit and is not used here). Root `[data-section="zippy-pricing-plans"]` (a `section`, optional `id` prop). Styling is Tailwind utility classes only (no custom class names, no `<style>` block); every colour, font and radius reads a theme token with the fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated. The section places no images. It has no top padding: it sits under the page heading.

## Structure

1. `section` (root): page background, ink text, `--font-sans`.
2. Inner `div`: `mx-auto w-[min(78.75rem,100%_-_3.75rem)]` (`100% - 5.25rem` from 810px).
3. Optional visually hidden `h2` (`srTitle`, default "Plans and prices").
4. `ul` grid of plans, one `li` per plan (`data-item="plan"`, entrance target, `data-stagger="plans"`) holding `PlanCard.astro`:
   - `article` card, flex column, full height, tone from `cardTones` in `variants.ts` (`plain`: `--color-surface` card on the white page; `featured`: accent card with white text), no border, no shadow;
   - plan name `h3`;
   - price `p`: the price `span` and the period `span`, baseline-aligned;
   - features `ul` with a 1px top rule (the divider): one `li` per feature: a 19px green check, or a 19px cross with the line dimmed and a visually hidden "(not included)";
   - the button link (pushed to the bottom with `mt-auto`, centred, 14.625rem wide), with a visually hidden "with the <plan>" and a 16px arrow.
5. `SectionMotion` island (`client:idle`), last in the root.

## Measurements

| Element | Below 810px | 810px to 1199px | From 1200px |
| --- | --- | --- | --- |
| Inner width | `min(78.75rem, 100% - 3.75rem)` | `min(78.75rem, 100% - 5.25rem)` | same |
| Inner padding | `3.75rem` bottom | `5rem` bottom | `7.125rem` bottom |
| Plans grid | one column, gap `1.5rem` | two columns, gap `1.5rem` | four columns, gap `1.5rem` (297px cards at 1440) |
| Card | padding `2.5rem`, radius `--radius-card` | same | same |
| Price row | top gap `2.25rem`, gap `0.625rem` | same | same |
| Feature list | inset `0 0.6875rem`, top gap `1.125rem`, rule then `2.4375rem` padding, row gap `0.8125rem`, bottom gap `2.3125rem` | same | inset `0 -0.3125rem` (the list and rule reach 5px past the text) |
| Feature row | gap `0.625rem` between icon and text | same | same |
| Button | width `14.625rem`, min height `4rem`, padding `0 1rem`, gap `0.625rem`, radius `--radius-button`, no wrap | same | same |

At 1440px each card is 297px wide and the section is about 740px tall.

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Plan name | `--font-sans` | 1.125rem | 500 | 1.7 | -0.01875rem |
| Price | `--font-display` | 2.25rem; 3.5rem from 810px | 600 | 1.1 | -0.1rem; -0.15625rem |
| Period | `--font-sans` | 1rem | 500 | 1.6 | -0.01875rem |
| Feature | `--font-sans` | 1rem | 500 | 1.6 | -0.01875rem |
| Button | `--font-sans` | 1rem | 600 | 1.6 | -0.01875rem |

Prices use `tabular-nums`.

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | section background, featured button fill |
| `--color-surface` | `#f5f7f9` | plain card fill, featured period text, featured button hover |
| `--color-ink` | `#0c1523` | text on plain cards, featured button label |
| `--color-ink-soft` | `#626a75` | excluded features on plain cards (5:1 on the card) |
| `--color-line` | `#e6e9ee` | divider on plain cards |
| `--color-accent` | `#4c3cff` | featured card fill, plain buttons, focus outline; mixed with white for excluded features on the featured card |
| `--color-accent-ink` | `#ffffff` | featured text, button labels, featured divider at 30%, excluded features on the featured card (82% over the accent, 4.6:1) |
| `--color-success` | `#2bd38b` | check marks |
| `--radius-card` | `10px` | cards |
| `--radius-button` | `12px` | buttons |
| `--font-display` / `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Entrance (`SectionMotion.tsx`, `client:idle`): each plan `li` carries `motion.rise` and `data-stagger="plans"`. The island sets `data-enter="hidden"` (opacity 0, `translate-y-[60px]`), turns on `data-motion="on"` on the root and flips each to `"shown"` when it is 12% inside the viewport; opacity 0.7s and translate 0.9s on `cubic-bezier(0.22,1,0.36,1)`, 90ms apart.
- Button hover: lifts 2px and its arrow moves 3px right over 300ms on `cubic-bezier(0.22,1,0.36,1)`; plain buttons darken (accent mixed 88% with black), the featured button turns `--color-surface`. `motion-reduce:` removes the transitions and the lift.
- Button focus-visible: `outline-2 outline-offset-3` in the accent (plain) or white (featured).
- Excluded features are dimmed and carry a visually hidden "(not included)"; icons are `aria-hidden`.
- Without JavaScript, with `prefers-reduced-motion: reduce` and in automated browsers the island does nothing and the cards show in place.

## Assets

No image files: checks, crosses and arrows are inline SVG.

## Responsive

- Below 810px: cards stacked in one column (330px wide at 390), feature list inset 11px from the text, 2.25rem prices, `3.75rem` bottom padding.
- From 810px: two columns, 3.5rem prices, `5rem` bottom padding.
- From 1200px: four columns, the feature list widened 5px each side, `7.125rem` bottom padding.
