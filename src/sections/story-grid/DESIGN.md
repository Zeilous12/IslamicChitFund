# Story grid — design spec

Section `story-grid` of the Zippy template. Entry `StoryGrid.astro`; helper files `StoryCard.astro` (one card), `CompanyLogo.astro` (drawn logo), `logos.ts` (logo glyph paths), `variants.ts` (tone, spacing and title-gap maps), `content.ts` (the `Story` type, sample title and nine sample stories) and the motion kit `SectionMotion.tsx`, `use-section-motion.ts`, `motion-classes.ts`, `reveal.ts`. Root `[data-section="zippy-story-grid"]` (a `section`, optional `id`). Styling is Tailwind utility classes only; every colour, font and radius reads a theme token with the fallback listed below. Cards are separated from the page by tone only: no border, no shadow. Sizes are in rem (1rem = 16px).

## Structure

1. `section` (root): background from `tones[tone].section`, padding from `spacings[spacing]`.
2. Inner `div`: `mx-auto w-[min(78.75rem,100%_-_3.75rem)]`.
3. Title wrapper `div` (`text-center`, entrance target) holding the title (`h2` by default, `h3` optional): `inline-block`, gradient fill clipped to the text, one `span` per line (`display: block` from 810px).
4. `ul` grid of cards (top margin from `titleGaps[spacing]`); one `li` per story (`data-item="post"`, entrance target, `data-stagger="cards"`).
5. `StoryCard` (`article`, `group/card`, `relative`, flex column, full height, card fill from `tones[tone].card`):
   - `CompanyLogo`: a two-colour SVG glyph (32 × 24 viewBox, first path accent, the rest `currentColor`) and the company name as a bold wordmark ending in an accent dot; or an `img` when `logo` is given;
   - title (`h3`, or `h4` under an `h3` section title) wrapping the link; the link's `::after` covers the whole card, so the card is one click target;
   - author row pinned to the bottom (`mt-auto`): round avatar (or a neutral round slot), name and role.
6. `SectionMotion` island (`client:idle`) as the last child.

## Measurements

| Element | Value |
| --- | --- |
| Container | `min(78.75rem, 100% - 3.75rem)`, centred |
| Padding `roomy` | `3.75rem 0`; `5rem 0` from 810px; `6.5625rem 0 8.9375rem` from 1200px |
| Padding `compact` | `3.75rem 0`; `5rem 0` from 810px; `5.5625rem 0 5.625rem` from 1200px |
| Title to cards | `2.5rem`; from 1200px `6.375rem` (`roomy`) or `3.9375rem` (`compact`) |
| Title | `padding-bottom: 0.06em` |
| Grid | 1 column; 2 from 810px; 3 from 1200px; gap `1.5625rem` |
| Card | padding `2.1875rem`, radius `--radius-card` |
| Logo | height `1.4375rem`; glyph `1.9375rem × 1.4375rem`; gap `0.5rem` |
| Card title | top margin `1.875rem` |
| Author row | top padding `3.25rem` (above it the free space of `mt-auto`), gap `0.625rem`, avatar `3.125rem` round |

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Section title | `--font-display` | 2.625rem; 3.75rem from 810px; 4.5rem from 1200px | 700 | 1.2 | -0.04em; -0.1875rem from 1200px |
| Wordmark | inherited (`--font-sans`) | 1.375rem | 700 | 1 | -0.04em |
| Card title | `--font-sans` | 1.25rem; 1.5rem from 810px | 600 | 1.3 | -0.026rem; -0.03125rem from 810px |
| Author name | `--font-sans` | 1.125rem | 600 | 1.5 | -0.01875rem |
| Author role | `--font-sans` | 1rem | 500 | 1.6 | -0.01875rem |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-surface` | `#f5f7f9` | band background (`band`), card fill (`plain`) |
| `--color-bg` | `#ffffff` | card fill (`band`), section background (`plain`) |
| `--color-ink` | `#0c1523` | text, card titles, names |
| `--color-ink-strong` | `#070b18` | logo wordmark and second glyph colour |
| `--color-ink-muted` | `#3b4147` | roles |
| `--color-accent` | `#4c3cff` | logo glyph and dot, card title hover, focus ring |
| `--color-surface-2` | `#eceff3` | avatar slot |
| `--color-heading-from` / `--color-heading-to` | `#0c0f23` / `#6a6d85` | title gradient (282deg, `to` at 0%, `from` at 100%) |
| `--radius-card` | `10px` | cards and the focus ring of the stretched link |
| `--font-sans` / `--font-display` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Entrance (`SectionMotion.tsx`, `client:idle`): the title wrapper and each card `li` carry `data-enter` and `motion.rise`; they rise 60px and fade in when 12% inside the viewport (opacity 0.7s, translate 0.9s, `cubic-bezier(0.22, 1, 0.36, 1)`), the cards 90ms apart.
- Card hover: the card rises `0.25rem` (`transition-[translate] duration-300`, same curve) and the title turns accent (`transition-[color] duration-200`). `motion-reduce:` removes the transition and the lift.
- Focus-visible: the link's own outline is off and its `::after` (the whole card) shows a 2px accent outline, offset 3px, with the card radius.
- Without JavaScript, with reduced motion and in automated browsers everything shows in place.

## Assets

- Avatars: square images shown at 50 × 50, `rounded-full object-cover`, `loading="lazy"`; the template passes Unsplash face crops from `src/data/photos.ts`. Without `avatar` a neutral round slot shows.
- Logos are inline SVG glyphs plus text (invented companies); `logo` accepts an image URL instead.

## Responsive

- Below 810px: one column; title lines run together; card titles 1.25rem; padding `3.75rem 0`.
- From 810px: two columns; each title line on its own row; card titles 1.5rem; padding `5rem 0`.
- From 1200px: three columns; title 4.5rem; padding and title gap per `spacing`.
