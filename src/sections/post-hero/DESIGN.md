# Case study hero — design spec

Section `post-hero` of the Zippy template. Entry `PostHero.astro`; helper files `content.ts` (the `Company`, `Author` and `Figure` types and sample copy), `logos.ts` (logo glyph paths), `CountUp.tsx` + `use-count-up.ts` (the count-up island) and the motion kit `SectionMotion.tsx`, `use-section-motion.ts`, `motion-classes.ts`, `reveal.ts`. Root `[data-section="zippy-post-hero"]` (a `section`, optional `id`). It is the first section of a story page and starts at y = 0 under the absolute site header, so its top padding includes the header height. Styling is Tailwind utility classes only; every colour and font reads a theme token with the fallback listed below. Sizes are in rem (1rem = 16px).

## Structure

1. `section` (root): page background, ink text.
2. Inner `div`: `mx-auto w-[min(78.75rem,100%_-_3.75rem)]`.
3. Head block (`text-center`, `text-left` from 810px):
   - logo row (entrance target): a two-colour SVG glyph (32 × 24 viewBox, first path accent, the rest `currentColor`) and the company name as a bold wordmark ending in an accent dot; or an `img` when `company.logo` is set;
   - title wrapper (entrance target) with the title (`h1` by default), `inline-block`, gradient fill clipped to the text, max width `56.25rem`;
   - author row (entrance target, omitted when `author` is null): round photo (or a neutral round slot) and a `p` with "`withLabel` name," and the role on a second line. Column and centred below 810px, row from 810px.
4. `hr`: a 1px rule in `--color-line`.
5. `ul` of figures: two-column grid below 810px, wrapping flex row from 810px; one `li` per figure (`data-item="stat"`, entrance target) with the figure `p` (`data-count`) and its caption.
6. `SectionMotion` (`client:load`) and `CountUp` (`client:idle`) islands as the last children.

## Measurements

| Element | Value |
| --- | --- |
| Container | `min(78.75rem, 100% - 3.75rem)`, centred |
| Section padding | `3.625rem 0 3.75rem`; top `6.5625rem` from 810px; bottom `7.0625rem` from 1200px |
| Logo | height `2rem`; glyph `2.6875rem × 2rem`; gap `0.75rem` |
| Title | top margin `1.5rem` (`2.625rem` from 810px); max width `56.25rem`; `padding-bottom: 0.06em` |
| Author row | top margin `1.5rem` (`2.375rem` from 810px), gap `0.625rem`, photo `3.5625rem` round |
| Rule | top margin `2.5rem` (`5.9375rem` from 810px), height 1px |
| Figures | top margin `2.5rem` (`3.9375rem` from 810px); grid gap `1rem` below 810px; from 810px gap `2.5rem 4rem`; column gap `8.75rem` from 1200px |
| Figure | flex column, gap `0.6875rem`; caption max width `17.5rem` |

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Wordmark | inherited (`--font-sans`) | 1.875rem | 700 | 1 | -0.04em |
| Title | `--font-display` | 2.625rem; 4.5rem from 810px; 5rem from 1200px | 700 | 1.2; 1.06 from 810px | -0.04em; -0.05em from 810px |
| Author line | `--font-sans` | 1.125rem | 400 | 1.7 | -0.01875rem |
| Figure | `--font-display` | 2.625rem; 3.75rem from 810px; 4.5rem from 1200px | 700 | 1.2 | -0.04em; -0.1875rem from 1200px |
| Caption | `--font-sans` | 1.125rem | 500 | 1.7 | -0.01875rem |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | section background |
| `--color-ink` | `#0c1523` | base text colour |
| `--color-ink-strong` | `#070b18` | wordmark and second glyph colour |
| `--color-ink-muted` | `#3b4147` | author line, captions |
| `--color-accent` | `#4c3cff` | glyph, wordmark dot, figures |
| `--color-line` | `#e6e9ee` | rule |
| `--color-surface-2` | `#eceff3` | photo slot |
| `--color-heading-from` / `--color-heading-to` | `#0c0f23` / `#6a6d85` | title gradient (282deg, `to` at 0%, `from` at 100%) |
| `--font-sans` / `--font-display` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Entrance on load (`SectionMotion.tsx`, `client:load`): logo, title and author (`data-stagger="hero"`) and the figures (`data-stagger="figures"`) carry `data-enter` and `motion.rise`; each rises 60px and fades in when 12% inside the viewport (opacity 0.7s, translate 0.9s, `cubic-bezier(0.22, 1, 0.36, 1)`, 90ms per step).
- Count-up (`CountUp.tsx` + `use-count-up.ts`, `client:idle`): each figure counts from 0 to its value over 1.4s with a cubic ease-out when it scrolls in, keeping prefix, suffix and decimals ("400%", "5x"); the final text is restored at the end and set as `aria-label`. The server HTML holds the final values.
- Without JavaScript, with reduced motion and in automated browsers neither island runs and everything shows in place.

## Assets

- Author photo: a square image shown at 57 × 57, `rounded-full object-cover`, `fetchpriority="high"`; the template passes an Unsplash face crop from `src/data/photos.ts`. Without it a neutral round slot shows.
- The logo is an inline SVG glyph plus text (invented companies); `company.logo` accepts an image URL instead.

## Responsive

- Below 810px: head block centred, author photo above the text; title 2.625rem; figures in two columns, left aligned.
- From 810px: left aligned, author row side by side; title 4.5rem; figures in a wrapping row 4rem apart.
- From 1200px: title 5rem, figures 4.5rem and `8.75rem` apart; bottom padding `7.0625rem`.
