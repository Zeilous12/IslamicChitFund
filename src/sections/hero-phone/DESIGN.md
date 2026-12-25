# Phone hero — design spec

Section `hero-phone` of the Zippy template. Entry `HeroPhone.astro`; helper files `PhoneBalance.astro` (the phone mockup), `FloatCard.astro` (the card floating over it), `mockup.ts` (mockup text, figures and row glyphs), `content.ts` (sample copy) and the entrance kit `SectionMotion.tsx` + `use-section-motion.ts` + `motion-classes.ts` (`reveal.ts` ships with the kit and is not used here). Root `[data-section="zippy-hero-phone"]` (a `section`, optional `id` prop). Styling is Tailwind utility classes only, plus one commented `@keyframes` in a `<style>` block (`zippy-hero-phone-float`); every colour, font and radius reads a theme token with the fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated.

## Structure

1. `section` (root): `overflow-hidden`, pale hero band, ink text, `--font-sans`. The site header is laid over its top, so the top padding clears it.
2. Inner grid: page width `w-[min(78.75rem,100%_-_3.75rem)]` (`100% - 5.25rem` from 810px).
3. Text cell (first in the DOM; entrance targets in stagger group `hero`): eyebrow `p` with a pill `span`, heading (`h1` by default; one `span` per line, block from 810px) with the gradient text fill, text `p`, button `p > a` with an arrow SVG.
4. Phone cell (`order-first` from 810px), sized to the visible part of the phone:
   - entrance wrapper (`motion.fromLeft`, `overflow-y-clip` so the phone is cut at the bottom of the cell) → scaled wrapper (`origin-top-left`) → `PhoneBalance` (`aria-hidden`);
   - float card: an absolutely placed, scaled wrapper → entrance wrapper (`motion.fade`) → `FloatCard` (`aria-hidden`, drifting).
5. `SectionMotion` island (`client:load`), last in the root.

`PhoneBalance.astro` draws, at 441 × 900: four 3px side buttons, a two-tone frame (outer ring `color-mix(ink-strong 70%, white)`, radius `4.375rem`, padding `0.3125rem`; inner `--color-ink-strong`, radius `4.0625rem`, padding `1.0625rem`), a white screen (radius `3rem`), a 205 × 30 notch, a status bar, the greeting with a bell (red dot) and a 42px avatar (photo or initials on `--color-accent-soft`), a 306 × 175 green balance card (radius `0.375rem`, a soft lighter circle, a three-dot menu, the "zippy" italic mark) with a grey next card peeking in, page dots, and a `--color-surface` panel with "Recent Transactions" and a `--color-surface-2` list of four rows (40px accent-soft glyph tile, name, category, amount in red or green, date; `divide-y`). `FloatCard.astro` is a 295px white card (radius `1rem`, padding `1.5625rem 1.875rem 1.75rem`) with an original two-tile glyph (accent and green rounded squares), a 1.5rem title and a 1.125rem text.

## Measurements

| Element | Below 810px | 810px to 1199px | From 1200px |
| --- | --- | --- | --- |
| Top padding (clears the header) | `6.25rem` | `8.75rem` | `10.25rem` |
| Bottom padding | 0 (the phone is cut by the band) | 0 | 0 |
| Grid | one column, gap `2.5rem` | `20.5625rem minmax(0, 33.1875rem)`, `justify-content: space-between`, gap `1.5rem` | `minmax(0, 1fr) 41.75rem` |
| Text cell top offset | 0, centred | `3rem`, left | `2.8125rem` |
| Eyebrow pill | padding `0.375rem 0.875rem`, radius `--radius-pill` | | |
| Eyebrow to heading | `0.875rem` | `1.5625rem` | |
| Heading to text | `0.875rem` | `1.5625rem` | |
| Text | max width `32.125rem` | | |
| Text to button | `1.875rem` | `2.25rem` | |
| Button | height `3.5rem`, padding `0 1.5rem`, gap `0.6875rem`, radius `--radius-button` | height `4rem` | |
| Phone cell | `13.5rem` × `21.0625rem`, phone `scale-[0.49]` | `20.5625rem` × `32.125rem`, `scale-[0.746]` | `27.5625rem` × `43.0625rem`, scale 1 |
| Float card wrapper | top `9.25rem`, left `7.8125rem`, `scale-[0.424]` | top `16.3125rem`, left `10.3125rem`, `scale-[0.746]` | top `24.5625rem`, left `12.6875rem`, scale 1 |

At 1440px the band is 853px tall, the phone starts at x 90, y 164 and shows its top 689px, the float card sits at x 293, y 557 and the text column starts at x 682.

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Eyebrow | `--font-sans` | 0.875rem | 600 | 1.6 | -0.01875rem |
| Heading | `--font-display` | 2.625rem; 4.75rem from 810px; 6.875rem from 1200px | 700 | 1 | -0.0954rem; -0.1727rem; -0.25rem |
| Text | `--font-sans` | 1.125rem | 400 | 1.7 | -0.01875rem |
| Button | `--font-sans` | 1rem | 600 | 1.6 | -0.01875rem |
| Float card title | `--font-sans` | 1.5rem | 600 | 1.3 | -0.03125rem |
| Float card text | `--font-sans` | 1.125rem | 400 | 1.7 | -0.01875rem |
| Mockup text | `--font-sans` | 0.6875rem to 1.5rem | 400 to 800 | 1.2 to 1.5 | inherited |

The heading fill is `linear-gradient(282deg, var(--color-heading-to) 0%, var(--color-heading-from) 100%)` clipped to the text.

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-hero` | `#f3f7fa` | band background |
| `--color-surface` | `#f5f7f9` | eyebrow pill, next card and transactions panel in the mockup |
| `--color-surface-2` | `#eceff3` | transaction list in the mockup |
| `--color-bg` | `#ffffff` | phone screen, float card |
| `--color-ink` | `#0c1523` | text, mockup text |
| `--color-ink-strong` | `#070b18` | phone frame, notch, side buttons |
| `--color-ink-soft` | `#626a75` | mockup captions and bell |
| `--color-heading-from` / `--color-heading-to` | `#0c0f23` / `#6a6d85` | heading gradient |
| `--color-accent` | `#4c3cff` | eyebrow text, button, focus outline, mockup glyphs and dots, card glyph |
| `--color-accent-ink` | `#ffffff` | button text, balance card text |
| `--color-accent-soft` | `#edebff` | glyph tiles and initials avatar in the mockup |
| `--color-success` | `#2bd38b` | balance card, card glyph |
| `--color-success-ink` | `#0b7a4b` | income amount in the mockup |
| `--color-danger` | `#d14343` | bell dot, spending amounts in the mockup |
| `--color-line` | `#e6e9ee` | page dots, mockup row dividers |
| `--radius-pill` / `--radius-button` | `999px` / `12px` | eyebrow pill / button |
| `--font-display` / `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Button hover: background `color-mix(in srgb, accent 88%, #000000)`, lifts `translateY(-2px)`, the arrow moves `translateX(3px)`; transitions 0.2s; `motion-reduce` keeps both still. Focus-visible: 2px accent outline, offset 3px.
- Entrance on load (`SectionMotion.tsx`, `client:load`): eyebrow, heading, text and button rise 60px one after another (`motion.rise`, group `hero`, 90ms apart), the phone slides in from 60px left (`motion.fromLeft`) and the float card fades in (`motion.fade`); opacity 0.7s, translate 0.9s, `cubic-bezier(0.22,1,0.36,1)`.
- Float card drift: `animate-[zippy-hero-phone-float_6s_ease-in-out_infinite]`, `translateY(0)` → `translateY(-8px)` → back; `motion-reduce:animate-none`. The drift sits on the card itself, the entrance on its wrapper, so the two never fight over a transform.
- Without JavaScript, with reduced motion and in automated browsers no entrance runs and everything shows in place.
- The float card and the cards in the mockup have no shadow: they are set apart by tone (white over the grey panel and the pale band).

## Assets

- No image files by default: the phone, cards and glyphs are HTML and inline SVG; mockup copy lives in `mockup.ts`.
- Optional `avatar`: a square face photo URL shown 42 × 42 in the phone's greeting row (decorative, empty alt); the template passes `face('tee', 42)` from its photo list (a free Unsplash photo). Without it the initials show.

## Responsive

- Below 810px: one centred column: eyebrow, 2.625rem heading, text and a 56px button, then the phone at 0.49 scale (216 × 337 visible) with the float card at 0.424 overlapping its right edge; 30px gutters.
- From 810px: phone left, text right (`20.5625rem minmax(0, 33.1875rem)`, spread apart), phone at 0.746, 4.75rem heading, 64px button; 42px gutters.
- From 1200px: columns `minmax(0, 1fr) 41.75rem`, full-size phone, 6.875rem heading.
