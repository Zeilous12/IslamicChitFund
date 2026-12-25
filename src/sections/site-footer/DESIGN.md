# Site footer — design spec

Section `site-footer` of the Zippy template. Entry `SiteFooter.astro`; helper files `Logo.astro` (the built-in mark and wordmark), `SocialIcon.astro` (the social glyphs) and `content.ts` (sample blurb, columns, socials and copyright). Root `[data-section="zippy-site-footer"]` (a `footer`). Styling is Tailwind utility classes only (no custom class names, no `<style>` block); every colour, font and radius reads a theme token with the fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated. No JavaScript.

## Structure

1. `footer` (root): white background, ink text, `--font-sans`.
2. Inner `div`: page width `w-[min(78.75rem,100%_-_3.75rem)]` (`100% - 5.25rem` from 810px).
3. Top grid:
   - brand block: logo link (`flex w-fit`, the `logoSrc` image or `Logo.astro`, `aria-label` "<brand> home"), blurb `p`, socials `ul` of round icon links (`aria-label` per network, `target="_blank"`, `rel="noopener"`);
   - `nav` "Footer": one `div` per column with an `h2` title and a `ul` of links.
4. Rule `div` (1px, `aria-hidden`).
5. Copyright `p`, centred.

`Logo.astro` draws a 32px accent tile with a white double zigzag (`size-[1.9375rem]`, 2rem from 1024px) and the lowercase wordmark (1.875rem, 600, `tracking-[-0.05em]`) in the current text colour.

## Measurements

| Element | Below 810px | 810px to 1199px | From 1200px |
| --- | --- | --- | --- |
| Inner padding | `3.75rem` top and bottom | `6.875rem` top, `3.9375rem` bottom | same |
| Top grid | one column, gap `2.5625rem` | one column, gap `3.75rem` | columns `20.25rem 1fr`, gap `11.0625rem` |
| Logo to blurb | `1.875rem` | | |
| Blurb | max width `20.25rem` | | |
| Blurb to socials | `1.8125rem` | `2.875rem` | |
| Socials | flex, gap `0.75rem`; each link a `1.75rem` circle | | |
| Link columns | one column, gap `1.875rem` | grid `16.25rem 21.25rem 1fr` | same (titles at x 591, 851, 1191 at 1440px) |
| Title to links | `1.9375rem` | `2rem` | |
| Link rows | gap `0.9375rem` | gap `1.75rem` | |
| Rule | top gap `2.5rem`, height 1px | top gap `6rem` | |
| Copyright | top gap `2.5625rem` | | |

At 1440px the footer is 581px tall.

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Wordmark | `--font-display` | 1.875rem | 600 | 1 | -0.05em |
| Blurb | `--font-sans` | 1rem | 400 | 1.6 | inherited |
| Column title | `--font-sans` | 1rem | 600 | 1.6 | -0.01875rem |
| Link | `--font-sans` | 1rem | 500 | 1.6 | -0.01875rem |
| Copyright | `--font-sans` | 1rem | 400 | 1.6 | -0.01875rem |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | footer background |
| `--color-ink` | `#0c1523` | logo wordmark, blurb, titles, social glyphs |
| `--color-ink-muted` | `#3b4147` | links, copyright |
| `--color-surface` | `#f5f7f9` | social circles |
| `--color-line` | `#e6e9ee` | rule |
| `--color-accent` | `#4c3cff` | logo tile, link and social hover, focus outline |
| `--color-accent-ink` | `#ffffff` | logo mark, social glyph on hover |
| `--font-display` / `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Links: hover turns them `--color-accent` (`transition: color 0.2s`).
- Social links: hover fills the circle with `--color-accent` and turns the glyph white (`transition: background-color 0.2s, color 0.2s`).
- Focus-visible on every link: 2px accent outline, offset 3px, 6px corners.
- No entrance animation; nothing moves, so reduced motion needs no change.
- The social circles are set apart by tone only (no ring).

## Assets

- No image files by default: the logo, social glyphs (x, facebook, instagram, github, linkedin; any other name draws a link glyph) and rule are inline SVG and CSS.
- `logoSrc` swaps the built-in mark for an image (`h-8 w-auto`, empty alt; the link carries the name).

## Responsive

- Below 810px: everything stacks: brand block, then the three columns one under another, then the rule and a centred copyright (two lines at 390px).
- From 810px: the three columns sit in a row (`16.25rem 21.25rem 1fr`) under the brand block, wider link spacing.
- From 1200px: the brand block (`20.25rem`) and the columns sit side by side with an `11.0625rem` gap.
