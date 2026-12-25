# Mockup split — design spec

Section `mockup-split` of the Zippy template. Entry `MockupSplit.astro`; helper files `CheckItem.astro` (one check-marked item), `content.ts` (types and the sample copy), `variants.ts` (literal class maps: per-mockup geometry, tones, heading, paragraph, button, idle float), `mockups/` (the four HTML/SVG product drawings and `Avatar.astro`) and the motion kit `SectionMotion.tsx`, `use-section-motion.ts`, `motion-classes.ts`, `reveal.ts`. Root `[data-section="zippy-mockup-split"]` (a `section`, optional `id` and `class`). Styling is Tailwind utility classes only, plus one `@keyframes` in the entry's `<style>`; every colour, font and radius reads a theme token with the fallback listed below. Sizes are in rem (1rem = 16px) unless given in px. No shadows and no borders: mockup cards are set apart by tone only.

## Structure

1. `section` root: `overflow-hidden`, background from `tone` (`white` → `--color-bg`, `band` → `--color-hero`), vertical padding from `layout[mockup].pad`.
2. Inner grid `mx-auto w-[min(78.75rem,100%_-_3.75rem)] gap-10`, one column; from 1200px the two columns of `layout[mockup].grid` with `justify-between`.
3. Mockup column (first in the markup, `aria-hidden="true"`, `data-enter`): a flex box that centres the drawing (`block` from 1200px); `layout[mockup].side` moves it to the right (`order-2`) for `candidates`. Inside, a `w-max` box carries the phone zoom (`layout[mockup].media`) and one drawing:
   - `bank` → `mockups/BankPanel.astro`: 491 × 564 grey panel (`--color-surface`, radius `--radius-panel`), the label "My Money Hub", a 409 × 228 ink bank card (radius 16px; the `brand` name, an original chip glyph in `--color-accent-light`, a wave in accent mixed 12% into ink, "Transactions 73" and "Total Balance: $74,330"), then a `ul` of two transfer rows (`data-item="row"`, 46px white icon tiles, a `divide-y` line between them).
   - `jobs` → `mockups/JobStats.astro`: 554 × 636 white card (radius 8px) with a six-month bar chart (views bar in `--color-accent-soft` behind the applications bar in `--color-accent`, June value badge in `--color-success`), dashed grid lines, two grey stat tiles (`data-item="stat"`) with green growth pills, three overlapping 60px avatars, "Team Builders" and a green Save pill.
   - `candidates` → `mockups/CandidateList.astro`: 529 × 414 grey window (radius 11px, `--color-surface-2` title bar with three white dots), three candidate rows (`data-item="row"`, 60px avatars, name, status check or spinner), a white "Choose User" field, and a 201 × 134 ink "Job Views" card overlapping the lower right corner and hanging 21px below the 541 × 414 canvas.
   - `trial` → `mockups/TrialCard.astro`: 441 × 420 grey card (radius 10px) with a 61px `--color-ink-muted` title bar, a person row (64px avatar), a 24px progress track with a 220px green fill, "Started / Complete", and Status (green check) and ID rows separated by `--color-line` rules.
4. Copy column (`min-w-0`, alignment from `layout[mockup].copy`): the title (`h2` default, `h3` via `headingLevel`; each `title` item is one desktop line, joined by a `br` hidden below 1200px), the optional paragraph, then an optional `ul` of `CheckItem` (`data-item="feature"`, item titles one level below the section title) and an optional button (`cta`).
5. `<SectionMotion client:idle />` as the last child.

## Measurements

| Element | Value |
| --- | --- |
| Container | `w-[min(78.75rem,100%_-_3.75rem)]` (1260px at 1440, 30px gutters on phones), gap `2.5rem` |
| bank | columns `491px minmax(0,605px)`, `items-stretch`; padding `0`; copy column `flex-col justify-between`, padding-block `0.9375rem`; gap above the items `2.375rem` (`0` from 1200px) |
| jobs | columns `554px minmax(0,605px)`, centred; padding-block `3.75rem` (`8.75rem` from 1200px); title→text `1.875rem` (`2rem`); text→items `2.375rem` (`7.0625rem`); text max width `37.8125rem` |
| candidates | columns `minmax(0,680px) 541px`, centred, mockup `order-2`; padding-block `3.75rem` (`8.125rem`); title→text `1.5rem`; text max width `34.4375rem` |
| trial | columns `441px minmax(0,655px)`, centred; padding top `0`, bottom `3.75rem` (`8.75rem`); title→text `1.5rem`; text max width `38.5rem` |
| Phone zoom (below 810px) | bank `0.672`, jobs `0.339`, candidates `0.374`, trial `0.449`; `1` from 810px |
| Check items | grid gap `1.875rem` (`2.5625rem` from 1200px); icon 34 × 34 (`2.125rem`), gap `1rem`; text box max width `26.0625rem`; title→sentence `0.75rem` |
| Button | height `3.5rem` (`4rem` from 810px), padding-inline `1.125rem` (`1.5rem`), gap `0.625rem`, radius `--radius-button` |

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Title | `--font-display` | 2.625rem; 3.75rem from 810px; 4.5rem from 1200px | 700 | 1.2 | -0.109375rem; -0.1875rem from 1200px |
| Paragraph | `--font-sans` | 1.125rem | 400 | 1.7 | -0.01875rem |
| Item title | `--font-sans` | 1.25rem; 1.5rem from 1200px | 600 | 1.3 | -0.026rem; -0.03125rem from 1200px |
| Item sentence | `--font-sans` | 1.125rem | 400 | 1.7 | -0.01875rem |
| Button | `--font-sans` | 1rem | 600 | 1.6 | -0.01875rem |
| Mockup text | `--font-sans` | 8px to 28px, set per element in `mockups/` | 300 to 700 | per element | per element |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | white tone, white mockup cards and fields |
| `--color-hero` | `#f3f7fa` | band tone |
| `--color-surface` | `#f5f7f9` | grey panels and cards on a white page, stat tiles |
| `--color-surface-2` | `#eceff3` | title bars, skeleton bars, progress track, neutral avatars |
| `--color-line` | `#e6e9ee` | row dividers inside mockups |
| `--color-ink` | `#0c1523` | text, bank card, Job Views card |
| `--color-ink-muted` | `#3b4147` | paragraph, item sentences, trial title bar |
| `--color-ink-soft` | `#626a75` | captions in mockups, grid lines (mixed 28% into white) |
| `--color-accent` | `#4c3cff` | check icons, button, bars, icons |
| `--color-accent-ink` | `#ffffff` | button text, text on ink |
| `--color-accent-light` | `#b4adff` | card chip |
| `--color-accent-soft` | `#edebff` | views bars, legend |
| `--color-success` / `--color-success-ink` | `#2bd38b` / `#0b7a4b` | checks, progress fill, Save, growth pills / green amount |
| `--color-heading-from` / `--color-heading-to` | `#0c0f23` / `#6a6d85` | title gradient (282deg) |
| `--radius-panel` | `20px` | bank panel |
| `--radius-button` | `12px` | button |
| `--font-display` / `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | title / everything else |

## States and motion

- Entrances (`SectionMotion.tsx`, hydrated `client:idle`, classes from `motion-classes.ts`): the mockup column slides in from 60px to the left (`motion.fromLeft`; from the right for `candidates`), the title, paragraph and button rise from 60px lower (`motion.rise`), the check items rise one after another (`data-stagger="items"`, 90ms steps). Opacity 0.7s, translate 0.9s, `cubic-bezier(0.22,1,0.36,1)`. Without scripts and with reduced motion nothing is hidden.
- Idle float (`zippy-mockup-split-float`, 6s ease-in-out, infinite, 8px up and back through `translate`) on the floating Job Views card; `motion-reduce:animate-none`.
- Button: hover lifts 2px (`-translate-y-0.5`) and darkens the accent 12% toward black, the arrow moves 4px right; 200ms ease-out; focus-visible 2px accent outline, offset 3px; reduced motion keeps it still.
- Optional parts render only when set: paragraph (`text`), check items (non-empty `items`), button (`cta` not `null`).

## Assets

- No image files: every mockup is HTML/CSS/SVG.
- `avatars` (URLs, in the order of the people in the drawing) fills the round avatars (`jobs` 3 × 60px, `candidates` 3 × 60px, `trial` 1 × 64px) with `object-fit: cover`, `loading="lazy"` and an empty alt (the mockup is decorative). Without photos a neutral grey circle with a head-and-shoulders glyph is drawn. The template passes face crops of hotlinked Unsplash photos from `src/data/photos.ts`.

## Responsive

- Below 810px: one column, mockup on top, scaled with CSS zoom (values above) and centred; copy left-aligned for `bank` and `jobs`, centred for `candidates` and `trial`; title 2.625rem.
- From 810px: mockups at full size, title 3.75rem, button 4rem tall.
- From 1200px: two columns per `layout`, title 4.5rem, copy left-aligned, the `br` line breaks of `title` apply.
