# Stat row — design spec

Section `stat-row` of the Zippy template. Entry `StatRow.astro`; helper files `content.ts` (the `Stat` type and sample figures), `CountUp.tsx` + `use-count-up.ts` (the count-up island) and the motion kit `SectionMotion.tsx`, `use-section-motion.ts`, `motion-classes.ts`, `reveal.ts`. Root `[data-section="zippy-stat-row"]` (a `section`, optional `id`). It follows a page heading directly, so it has no top padding. Styling is Tailwind utility classes only; every colour and font reads a theme token with the fallback listed below. Sizes are in rem (1rem = 16px).

## Structure

1. `section` (root): page background, ink text, bottom padding only.
2. `ul` (`aria-label` from `label`, default "Key figures"): `mx-auto w-[min(78.75rem,100%_-_3.75rem)]`, no bullets. Below 810px a centred column; from 810px a wrapping row, `justify-between`, items vertically centred against each other, text left aligned.
3. One `li` per stat (`data-item="stat"`, entrance target): a column with
   - the figure `p` (`data-count`, accent colour, `tabular-nums`);
   - the caption `p`; a `\n` in the caption breaks the line from 810px (`whitespace-pre-line`, normal wrapping below 810px).
4. `SectionMotion` (`client:idle`) and `CountUp` (`client:idle`) islands as the last children.

## Measurements

| Element | Value |
| --- | --- |
| Container | `min(78.75rem, 100% - 3.75rem)`, centred |
| Section padding | `0 0 3.75rem`; bottom `6.5625rem` from 810px |
| List gap | `2rem` (column, below 810px); `2.5rem 2.5rem` from 810px (row and column gap of the wrapping row) |
| Stat | flex column, gap `0.6875rem` |

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Figure | `--font-display` | 2.625rem; 3.75rem from 810px; 4.5rem from 1200px | 700 | 1.2 | -0.04em; -0.1875rem from 1200px |
| Caption | `--font-sans` | 1.125rem | 500 | 1.7 | -0.01875rem |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | section background |
| `--color-ink` | `#0c1523` | base text colour |
| `--color-accent` | `#4c3cff` | figures |
| `--color-ink-muted` | `#3b4147` | captions |
| `--font-sans` / `--font-display` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Entrance (`SectionMotion.tsx`, `client:idle`): each `li` carries `data-enter`, `data-stagger="stats"` and `motion.rise`; it rises 60px and fades in when 12% inside the viewport (opacity 0.7s, translate 0.9s, `cubic-bezier(0.22, 1, 0.36, 1)`, 90ms per step).
- Count-up (`CountUp.tsx` + `use-count-up.ts`, `client:idle`): each `[data-count]` element counts from 0 to the value it already shows over 1.4s with a cubic ease-out, the first time it is 12% inside the viewport. Prefix, suffix and decimals are kept ("86k", "4.8"); the final text is restored at the end and set as `aria-label` before counting. The server HTML holds the final values.
- Without JavaScript, with `prefers-reduced-motion: reduce` and in automated browsers neither island runs and the final figures show in place.

## Assets

- No image files.

## Responsive

- Below 810px: stats stacked and centred, `2rem` apart; figures 2.625rem; captions wrap normally.
- From 810px: one row spread with `justify-between` (wraps when narrow), left aligned; figures 3.75rem; bottom padding `6.5625rem`.
- From 1200px: figures 4.5rem with -0.1875rem tracking.
