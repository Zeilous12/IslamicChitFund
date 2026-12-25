# Case study body — design spec

Section `post-body` of the Zippy template. Entry `PostBody.astro`; helper files `content.ts` (the `Block` and `Facts` types, sample facts, labels and article) and the motion kit `SectionMotion.tsx`, `use-section-motion.ts`, `motion-classes.ts`, `reveal.ts`. Root `[data-section="zippy-post-body"]` (a `section`, optional `id`). Styling is Tailwind utility classes only; every colour, font and radius reads a theme token with the fallback listed below. Sizes are in rem (1rem = 16px).

## Structure

1. `section` (root): grey band (`--color-surface`).
2. Grid: `mx-auto w-[min(78.75rem,100%_-_3.75rem)]`, one column, two columns (`17.125rem` sidebar + article) from 1000px.
3. `aside` (`aria-label` from `factsLabel`, entrance target from the left), max width `17.125rem`; up to three groups (`data-item="card"`), each with a bottom hairline rule:
   - About: small uppercase label, description `p`, optional website link `p > a` (accent);
   - Industry: label and value;
   - Features used: label and a `ul` of features, each an underlined link when it has `href`.
4. `article`: a flex column of blocks in the order of `blocks`:
   - `heading` → `h2` (or `h3`), with a small extra top margin after the first block;
   - `paragraph` → `p` with `whitespace-pre-line` (a blank line inside the text starts a second paragraph one line below);
   - `list` → `ul` with disc bullets;
   - `photo` → a rounded `873 / 513` frame with the `photo` prop image, or a neutral slot with an image glyph.
   Every block is an entrance target.
5. `SectionMotion` island (`client:idle`) as the last child.

## Measurements

| Element | Value |
| --- | --- |
| Container | `min(78.75rem, 100% - 3.75rem)`, centred |
| Section padding | `3.75rem 0`; `7.25rem 0 7.9375rem` from 810px |
| Grid | row gap `7.1875rem` (stacked); from 1000px columns `17.125rem minmax(0, 1fr)`, column gap `4rem` (`7.0625rem` from 1200px) |
| Sidebar group | padding `1.75rem 0` (first group no top padding), bottom border 1px |
| Label to value | `1.125rem` (About, Features), `1.1875rem` (Industry); link top margin `1.1875rem` |
| Feature list | gap `0.625rem` |
| Article | flex column, gap `2rem`; heading after another block `+0.4375rem` |
| List | left padding `1.25rem` |
| Photo | aspect ratio `873 / 513`, radius `0.75rem` |

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Sidebar label | `--font-sans` | 0.75rem, uppercase | 400 | 1.6 | -0.01875rem |
| Sidebar value / link | `--font-sans` | 1rem | 400 | 1.6 | -0.01875rem |
| Article heading | `--font-display` | 1.75rem | 700 | 1.2 | -0.09375rem |
| Article text and lists | `--font-sans` | 1rem | 400 | 1.2 | inherited |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-surface` | `#f5f7f9` | band background |
| `--color-ink` | `#0c1523` | text, headings, values |
| `--color-ink-muted` | `#3b4147` | sidebar labels |
| `--color-line` | `#e6e9ee` | sidebar group rules |
| `--color-accent` | `#4c3cff` | website link, feature link hover, focus ring |
| `--color-surface-2` | `#eceff3` | photo slot |
| `--color-ink-soft` | `#626a75` | photo slot glyph |
| `--font-sans` / `--font-display` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Entrance (`SectionMotion.tsx`, `client:idle`): the sidebar uses `motion.fromLeft` (slides in from 60px left), every article block uses `motion.rise` (rises 60px); opacity 0.7s, translate 0.9s, `cubic-bezier(0.22, 1, 0.36, 1)`, when 12% inside the viewport.
- Photo hover: the image zooms to `scale-103` over 500ms with the same curve; `motion-reduce:transition-none`.
- Links: website link underlines on hover; feature links turn accent on hover (`transition-[color] duration-200`); focus-visible 2px accent outline, offset 3px, radius 2px.
- Without JavaScript, with reduced motion and in automated browsers everything shows in place.

## Assets

- Article photo: shown at 873 × 513 (`object-cover`, `loading="lazy"`); the template passes an Unsplash photo of a team of men from `src/data/photos.ts`. Without `photo` a neutral slot with an image glyph shows.

## Responsive

- Below 810px: sidebar above the article, `7.1875rem` apart; padding `3.75rem 0`.
- From 810px: padding `7.25rem 0 7.9375rem`; still stacked.
- From 1000px: sidebar (`17.125rem`) beside the article, column gap `4rem`.
- From 1200px: column gap `7.0625rem`.
