# Not found — design spec

Section `not-found` of the Zippy template. Entry `NotFound.astro`; helper files are the motion kit `SectionMotion.tsx`, `use-section-motion.ts`, `motion-classes.ts`, `reveal.ts`. Root `[data-section="zippy-not-found"]` (a `section`, optional `id`). It is the only section of the 404 page and starts at y = 0 under the absolute site header, so its top padding includes the header height. Styling is Tailwind utility classes only; every colour and font reads a theme token with the fallback listed below. Sizes are in rem (1rem = 16px).

## Structure

1. `section` (root): page background, everything centred.
2. Inner `div`: `mx-auto w-[min(78.75rem,100%_-_3.75rem)]`.
3. Code wrapper `div` (entrance target) with the large `code` `p` ("404" by default): `inline-block`, gradient fill clipped to the text, `aria-hidden="true"`.
4. Title (`h1` by default, `h2` optional).
5. Text `p`.
6. `SectionMotion` island (`client:load`) as the last child.

## Measurements

| Element | Value |
| --- | --- |
| Container | `min(78.75rem, 100% - 3.75rem)`, centred |
| Section padding | `6rem 0 9.875rem`; top `8rem` from 810px; `10.4375rem 0 10.5625rem` from 1200px |
| Title | top margin `0.375rem` (`0.9375rem` from 810px) |
| Text | top margin `1.125rem` (`1.1875rem` from 810px), max width `31.5rem`, centred |

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Code | `--font-display` | 10.375rem; 18rem from 810px; 24rem from 1200px | 500 | 1 | -0.05em |
| Title | `--font-display` | 2.25rem; 3.5rem from 810px | 600 | 1.1 | -0.1rem; -0.15625rem from 810px |
| Text | `--font-sans` | 1rem; 1.25rem from 810px | 400 | 1.7 | -0.01875rem |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | section background |
| `--color-ink` | `#0c1523` | title |
| `--color-ink-muted` | `#3b4147` | text |
| `--color-heading-from` | `#0c0f23` | code gradient, dark end (80%) |
| `--color-heading-to` | `#6a6d85` | code gradient, slate end (20%) |
| `--font-sans` / `--font-display` | `ui-sans-serif, system-ui, sans-serif` | see Type |

The code fill is `linear-gradient(282deg, var(--color-heading-to) 20%, var(--color-heading-from) 80%)` with `bg-clip-text text-transparent`.

## States and motion

- Entrance on load (`SectionMotion.tsx`, `client:load`, `data-stagger="page"`): the code fades in (`motion.fade`), then the title and the text rise 60px (`motion.rise`); opacity 0.7s, translate 0.9s, `cubic-bezier(0.22, 1, 0.36, 1)`, 90ms per step.
- Without JavaScript, with reduced motion and in automated browsers everything shows in place.
- No interactive elements (the page header and footer hold the navigation).

## Assets

- No image files: the large code is live text.

## Responsive

- Below 810px: code 10.375rem, title 2.25rem, text 1rem; padding `6rem 0 9.875rem`.
- From 810px: code 18rem, title 3.5rem, text 1.25rem; top padding `8rem`.
- From 1200px: code 24rem; padding `10.4375rem 0 10.5625rem`.
