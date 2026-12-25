# Compare table — design spec

Section `compare-table` of the Zippy template. Entry `CompareTable.astro`; helper files `content.ts` (the sample plans and rows), `Value.astro` (one cell value) and `SectionMotion.tsx` + `use-section-motion.ts` + `motion-classes.ts` (the entrance island and its classes; `reveal.ts` ships with the kit and is not used here). Root `[data-section="zippy-compare-table"]` (a `section`, optional `id` prop). Styling is Tailwind utility classes only (no custom class names, no `<style>` block); every colour and font reads a theme token with the fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated. The section places no images. It has no top padding: it follows the plan cards.

## Structure

1. `section` (root): page background, ink text, `--font-sans`.
2. Inner `div`: `mx-auto w-[min(78.75rem,100%_-_3.75rem)]` (`100% - 5.25rem` from 810px).
3. Title wrapper `div` (entrance target), centred, holding the title (`h2` by default, `h3` optional), `inline-block`, one `span` per title line (`block` from 810px).
4. Wide table wrapper `div` (entrance target; `hidden` below 810px, `overflow-x-auto`), holding one `table` (`table-fixed`, `border-collapse`, min width `45rem`):
   - visually hidden `caption`;
   - `thead` row: an empty first cell, then one `th scope="col"` per plan (`data-item="plan"`) with the plan name and price on two lines;
   - `tbody`: one `tr` per feature (`data-item="feature"`) with a 1px bottom rule: `th scope="row"` label, then one `td` per plan holding `Value.astro`.
5. Phone tables wrapper `div` (shown below 810px only): one `table` per plan (entrance target, `data-stagger="plans"`; the plans are counted once, on the desktop header cells) with a visible `caption` (plan name and price) and one row per feature: `th scope="row"` label and the plan's value.
6. `Value.astro`: `true` draws a 20px green check (stroke 2) plus a visually hidden "Included"; `false` draws nothing in the wide table (a 20px red cross in the phone tables) plus a visually hidden "Not included"; a string shows as medium text.
7. `SectionMotion` island (`client:idle`), last in the root.

## Measurements

| Element | Below 810px | From 810px |
| --- | --- | --- |
| Inner width | `min(78.75rem, 100% - 3.75rem)` | `min(78.75rem, 100% - 5.25rem)` |
| Inner padding | `3.75rem` bottom | `8.5625rem` bottom |
| Table top gap | `5.125rem` | `5.125rem` |
| Wide table | n/a | five equal columns (252px at 1440), min width `45rem` |
| Plan header cell | n/a | padding `2.0625rem 0.5rem 0`, price `0.625rem` below the name |
| Body cell | padding `1.8125rem 0` (label `0.75rem` right) | padding `1.8125rem 0.5rem` (label `1rem` right) |
| Row rule | 1px bottom | 1px bottom |
| Phone tables | stacked, gap `1.4375rem`; caption `1.25rem` bottom padding | n/a |

Each feature row is 82px tall; at 1440px the section is about 900px tall.

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Title | `--font-display` | 2.625rem; 3.875rem from 810px; 4.5rem from 1200px | 700 | 1.2 | -0.109375rem; -0.16rem; -0.1875rem |
| Plan name | `--font-sans` | 1rem | 600 | 1.5 | -0.0125rem |
| Plan price | `--font-sans` | 1.25rem | 600 | 1.5 | -0.03125rem |
| Feature label | `--font-sans` | 1rem | 400 | 1.5 | inherited |
| Text value | `--font-sans` | 1rem | 500 | 1.5 | inherited |

The title is filled with `linear-gradient(282deg, --color-heading-to 0%, --color-heading-from 100%)` clipped to the text.

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | section background |
| `--color-ink` | `#0c1523` | all table text |
| `--color-line` | `#e6e9ee` | row rules |
| `--color-success` | `#2bd38b` | check marks |
| `--color-danger` | `#d14343` | crosses in the phone tables |
| `--color-heading-from` / `--color-heading-to` | `#0c0f23` / `#6a6d85` | title gradient |
| `--font-display` / `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Entrance (`SectionMotion.tsx`, `client:idle`): the title wrapper, the wide table wrapper and each phone table carry `motion.rise` (phone tables with `data-stagger="plans"`). The island sets `data-enter="hidden"` (opacity 0, `translate-y-[60px]`), turns on `data-motion="on"` on the root and flips each to `"shown"` when it is 12% inside the viewport; opacity 0.7s and translate 0.9s on `cubic-bezier(0.22,1,0.36,1)`.
- No hover states (nothing in the table is interactive).
- Without JavaScript, with `prefers-reduced-motion: reduce` and in automated browsers the island does nothing and the tables show in place.

## Assets

No image files: checks and crosses are inline SVG.

## Responsive

- Below 810px: 2.625rem title, then one two-column table per plan, stacked, each with its name and price as the caption; missing features show a red cross.
- From 810px: one five-column table (it scrolls sideways inside its wrapper below `45rem`), 3.875rem title with one line per title item, `8.5625rem` bottom padding; missing features are blank.
- From 1200px: 4.5rem title.
