# Steps accordion — design spec

Section `steps-accordion` of the Zippy template. Entry `StepsAccordion.astro`; helper files `PhoneExpenses.astro` (the phone mockup), `mockup.ts` (its text, figures and row glyphs), `content.ts` (sample heading, text and steps), `Accordion.tsx` + `use-accordion.ts` (the open/close island) and the entrance kit `SectionMotion.tsx` + `use-section-motion.ts` + `motion-classes.ts` (`reveal.ts` ships with the kit and is not used here). Root `[data-section="zippy-steps-accordion"]` (a `section`, optional `id` prop). Styling is Tailwind utility classes only (no custom class names, no `<style>` block); every colour, font and radius reads a theme token with the fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated.

## Structure

1. `section` (root): white background, ink text, `--font-sans`.
2. Inner grid (`items-center`): page width `w-[min(78.75rem,100%_-_3.75rem)]` (`100% - 5.25rem` from 810px).
3. Phone cell (`motion.fromLeft`, centred): a sized box holding an absolutely placed wrapper with `origin-top-left` and a scale, which holds `PhoneExpenses` (decorative, `aria-hidden`).
4. Text cell (`motion.rise`, max width `33.0625rem` from 810px): heading (`h2` by default; one `span` per line, block from 810px) with the gradient text fill, text `p`, then the steps list (`divide-y`): one `div` per step (`data-item="step"`, `data-state`), each with a title element (`h3`) wrapping a `button` (chevron SVG + label, `aria-expanded`, `aria-controls`) and a `role="region"` panel (`aria-labelledby`) whose inner `div` holds the step text.
5. `Accordion` island (`client:load`), then `SectionMotion` (`client:idle`), last in the root.

`PhoneExpenses.astro` draws, at 365 × 718: four side buttons (3px wide), a two-tone frame (outer ring `color-mix(ink-strong 70%, white)`, radius `3.625rem`, padding `0.3125rem`; inner `--color-ink-strong`, radius `3.3125rem`, padding `0.9375rem`), a screen (radius `2.5rem`, `--color-surface`), a 160 × 30 notch, a green header (status bar, "In & Out" with a search glyph, balance label, `$8,420.00` with a plus tile, a rule and the trend line), tabs with "Sort by", a white list card of five transactions (32px glyph tile, name, category, red amount, date; `divide-y`) and a white tab bar with four glyphs and a home indicator.

## Measurements

| Element | Below 810px | 810px to 1199px | From 1200px |
| --- | --- | --- | --- |
| Inner padding | `3.75rem` top, `3.8125rem` bottom | `8.4375rem` top and bottom | `8.4375rem` top, `8.1875rem` bottom |
| Grid | one column, gap `2.5rem` | `1fr 1fr`, gap `2.5rem` | `33.8125rem 1fr`, gap `6.375rem` |
| Phone box | `7.625rem` × `15rem`, mockup `scale-[0.3342]` | `22.8125rem` × `44.875rem`, scale 1 | same |
| Heading to text | `1.8125rem` | `1.375rem` | |
| Text to steps | `4.375rem` | `5.875rem` | |
| Step | bottom padding `1.25rem`; button top padding `1.25rem`, gap `1.25rem` | | |
| Chevron | `1.75rem` (28px), stroke 2 | | |
| Step text | top gap `0.625rem`, left inset `3rem` | | |

At 1440px the section is 985px tall; the phone sits at x 178 and the text column at x 733.

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Heading | `--font-display` | 2.625rem; 3.875rem from 810px; 4.5rem from 1200px | 700 | 1.2 | -0.109375rem; -0.16rem; -0.1875rem |
| Text | `--font-sans` | 1.125rem | 400 | 1.7 | -0.01875rem |
| Step title | `--font-sans` | 1.25rem | 500 | 1.7 | -0.01875rem |
| Step text | `--font-sans` | 1rem | 400 | 1.6 | inherited |
| Mockup text | `--font-sans` | 0.5625rem to 1.5rem (labels 0.6875rem, balance 1.5rem bold) | 400 to 700 | 1.2 to 1.5 | inherited |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | section, list card and tab bar in the mockup |
| `--color-ink` | `#0c1523` | heading base, step titles, mockup row names and glyphs |
| `--color-ink-strong` | `#070b18` | phone frame, notch, side buttons, home indicator |
| `--color-ink-muted` | `#3b4147` | text and step text |
| `--color-ink-soft` | `#626a75` | mockup captions and tab bar glyphs |
| `--color-heading-from` / `--color-heading-to` | `#0c0f23` / `#6a6d85` | heading gradient |
| `--color-accent` | `#4c3cff` | step title hover, focus outline, active tab and chart glyph in the mockup |
| `--color-accent-ink` | `#ffffff` | mockup header text and tiles |
| `--color-success` | `#2bd38b` | mockup header |
| `--color-danger` | `#d14343` | mockup amounts |
| `--color-surface` | `#f5f7f9` | mockup screen and glyph tiles |
| `--color-line` | `#e6e9ee` | step dividers, mockup row dividers |
| `--font-display` / `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Accordion (`Accordion.tsx` + `use-accordion.ts`, `client:load`): it finds the section root with `closest('[data-section]')`, writes `data-state="closed"` on every step but the first and keeps `aria-expanded` in step; a click opens that step and closes the others, or closes it when open. The panel animates `grid-template-rows` `1fr` ↔ `0fr` over 0.38s `cubic-bezier(0.22,0.8,0.24,1)`; a closed panel turns `invisible` after the collapse. The chevron points up when open and turns 180deg when closed (0.35s, same curve). Without JavaScript every step stays open.
- Step button: hover turns the title `--color-accent` (0.2s); focus-visible 2px accent outline, offset 2px, 8px corners.
- Entrance (`SectionMotion.tsx`, `client:idle`): the phone slides in from 60px left (`motion.fromLeft`), the text column rises 60px (`motion.rise`); opacity 0.7s, translate 0.9s, `cubic-bezier(0.22,1,0.36,1)`.
- `prefers-reduced-motion`: the accordion and chevron transitions are off (`motion-reduce:transition-none`) and no entrance runs; the same holds without JavaScript and in automated browsers.

## Assets

No image files: the phone mockup is HTML and inline SVG; its copy and figures live in `mockup.ts`.

## Responsive

- Below 810px: one column, the phone scaled to 122 × 240 on top, heading and text centred, 30px gutters.
- From 810px: two equal columns, the phone at full size, heading and text left aligned, 42px gutters.
- From 1200px: columns `33.8125rem 1fr` with a `6.375rem` gap, 4.5rem heading.
