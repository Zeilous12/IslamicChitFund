# Feature trio — design spec

Section `feature-trio` of the Zippy template. Entry `FeatureTrio.astro`; helper files `FeatureIcon.astro` (the icon drawings), `icons.ts` (line icon paths), `variants.ts` (literal class maps per layout), `content.ts` (sample items) and the entrance kit `SectionMotion.tsx` + `use-section-motion.ts` + `motion-classes.ts` (`reveal.ts` ships with the kit and is not used here). Root `[data-section="zippy-feature-trio"]` (a `section` with `data-layout`, optional `id` prop). Styling is Tailwind utility classes only (no custom class names, no `<style>` block); every colour and font reads a theme token with the fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated.

## Structure

1. `section` (root): white background, ink text, `--font-sans`.
2. Inner `div`: page width `mx-auto w-[min(78.75rem,100%_-_3.75rem)]` (`100% - 5.25rem` from 810px) plus the layout's padding.
3. Optional visually hidden `h2` (`srTitle`).
4. `ul` grid, one `li` per feature (`data-item="feature"`, entrance target `data-enter`, `data-stagger="features"`):
   - `FeatureIcon` (decorative, `aria-hidden`);
   - body `div`: title (`h3` by default, `titleLevel`) and text `p`.
5. `SectionMotion` island (`client:idle`), last in the root.

Layouts (`layouts` in `variants.ts`):
- `dot` (default): icon above the body; the icon is a 51 × 46 box with a 33px green circle in the bottom-right corner and a 36px ink line icon in the top-left corner over it.
- `tile`: icon left of the body from 810px; the icon is a 40px soft-accent circle holding a 20px accent line icon.

## Measurements

| Element | `dot` | `tile` |
| --- | --- | --- |
| Inner padding, below 810px | `3.75rem` top and bottom | `3.75rem` top and bottom |
| Inner padding, 810px to 1199px | `6.25rem` top, `6.3125rem` bottom | `6.25rem` top, `5.6875rem` bottom |
| Inner padding, from 1200px | `6.75rem` top, `7.125rem` bottom | as above |
| Grid, below 810px | one column, gap `1.875rem`, centred | one column, gap `1.875rem`, centred |
| Grid, from 810px | 3 columns, column gap `1.90625rem`, left | 3 columns, column gap `2rem`, left |
| Grid, from 1200px | column gap `6.46875rem` | column gap `5.34375rem` |
| Item | flex column (centred below 810px) | flex column centred, gap `1.5625rem`; row from 810px, gap `1rem` |
| Icon to title | `1.5625rem` (body margin) | side by side |
| Title to text | `0.625rem` | `0.625rem` |
| Dot icon box | `3.1875rem` × `2.875rem`; dot `2.0625rem` circle bottom-right; line icon `2.25rem` top-left, stroke 1.3 | — |
| Tile icon | — | `2.5rem` circle; line icon `1.25rem`, stroke 1.9 |

At 1440px the `dot` columns are 351px wide (x 90, 544, 999) and the band is 411px tall.

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Title (`dot`) | `--font-sans` | 1.25rem; 1.5rem from 810px | 600 | 1.3 | -0.026rem; -0.03125rem from 810px |
| Title (`tile`) | `--font-sans` | 1.25rem | 600 | 1.3; 1.7 from 810px | -0.01875rem |
| Text | `--font-sans` | 1rem | 400 | 1.6 | -0.01875rem |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | section background |
| `--color-ink` | `#0c1523` | titles, `dot` line icons |
| `--color-ink-muted` | `#3b4147` | text |
| `--color-success` | `#2bd38b` | green dot behind the `dot` icons |
| `--color-accent` | `#4c3cff` | `tile` icons |
| `--color-accent-soft` | `#edebff` | `tile` icon circle |
| `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | all text |

## States and motion

- Entrance (`SectionMotion.tsx`, `client:idle`): each `li` carries `motion.rise` from `motion-classes.ts`. The island sets `data-enter="hidden"` (opacity 0, `translate-y-[60px]`), turns on `data-motion="on"` on the root and flips each item to `"shown"` when it is 12% inside the viewport; opacity 0.7s and translate 0.9s on `cubic-bezier(0.22,1,0.36,1)`, 90ms apart per item.
- Without JavaScript, with `prefers-reduced-motion: reduce` and in automated browsers nothing is hidden: the items show in place.
- No hover or focus states (nothing in the section is interactive).

## Assets

No image files: the icons are inline SVG paths from `icons.ts` (`sliders`, `pie`, `chart`, `bolt`, `download`, `apps`) and CSS circles.

## Responsive

- Below 810px: one centred column, icon above the title, 1.25rem titles, 30px side gutters, `3.75rem` vertical padding.
- From 810px: three columns, left aligned; `tile` items put the icon left of the body; `dot` titles grow to 1.5rem; 42px side gutters.
- From 1200px: wider column gaps (`6.46875rem` for `dot`, `5.34375rem` for `tile`) and the `dot` padding becomes `6.75rem` / `7.125rem`.
