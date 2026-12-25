# Zippy — design spec

Zippy is a light SaaS and fintech website template (Astro 7, Tailwind CSS v4, static output): a white page, a pale blue-grey hero band, light grey bands, navy ink, one violet brand colour, huge bold headings filled with a dark-to-slate gradient, and product UI (phones, dashboards, cards) drawn in HTML/SVG. This file is the template-level spec a builder needs to rebuild it. Every value is read from the code: tokens from `src/styles/theme.css`, base rules from `src/styles/global.css`, the shell from `src/layouts/BaseLayout.astro` and `SiteLayout.astro`, and section styles from `src/sections/*/` (each section has its own `DESIGN.md` with exact measurements). Sizes are in rem with 1rem = 16px unless written in px.

## How the styling is built

- `src/styles/global.css` imports Tailwind, `@fontsource-variable/inter` and `theme.css`, then a small base layer: `html` gets the `--color-bg` background, `--color-ink` text, `--font-sans` and `text-rendering: optimizeLegibility`; `body` gets `min-height: 100dvh` and `overflow-x: clip`; `:focus-visible { outline: 2px solid var(--color-accent); outline-offset: 3px; }`; text selection is the accent at 22% over `--color-ink` text; smooth scrolling unless motion is reduced; with `prefers-reduced-motion: reduce` every animation and transition is cut to 0.01ms.
- `theme.css` is one `@theme static` block. Each token becomes a Tailwind utility (`bg-surface`, `text-ink-muted`, `rounded-card` …) and a `:root` custom property.
- Each section is self-contained and styled with Tailwind utility classes only (no custom class names, no `<style>` block except commented `@keyframes zippy-<section>-<name>`). Every token is read with a fallback equal to its value (`bg-(--color-accent,#4c3cff)`, `rounded-(--radius-card,10px)`, `font-(family-name:--font-display,ui-sans-serif,system-ui,sans-serif)`), so a section renders the same when copied into another Tailwind v4 project; exact sizes are arbitrary values and variants are literal class maps in a `variants.ts` next to the component.
- Interactive parts and motion are React islands (`@astrojs/react`): `HeaderMenu.tsx` (morphing menu and drawer, `client:load`), `Accordion.tsx` (steps), `DemoForm.tsx` (contact form), `CountUp.tsx` (figures) and `SectionMotion.tsx` (scroll entrances; `client:load` in first sections, `client:idle` elsewhere), with their logic in `use-*.ts` hooks. Markup stays server-rendered and passed in as children; state is written as data attributes (`data-state`, `data-enter`, `data-motion`) that Tailwind variants read.
- Pages never carry design values: they spread content from `src/content/*.ts` into sections. `SiteLayout.astro` renders the header (laid over the first section), the page sections and the footer.

## Layout grid and content width

- Content width: `width: min(78.75rem, 100% - 3.75rem)` (1260px at 1440, 30px side gutters on phones) in almost every section, centred with `margin-inline: auto`; a few sections narrow it to `min(78.75rem, 100% - 5.25rem)` on phones (42px gutters) or to `min(58.125rem, …)` (930px, the comparison table). The header bar uses `min(78.75rem, 100% - 2.5rem)` (20px phone gutters).
- Text measures inside: lead text max widths `33.0625rem`–`56.25rem` as written per section (for example `43.6875rem` in the story grid head, `52.75rem` in the contact head).
- Page shell (`BaseLayout.astro`): `body` is `flex min-h-dvh flex-col antialiased`; `main#main` (`tabindex="-1"`) sits between the header and footer slots; a "Skip to content" link is screen-reader-only until focused.
- The header is `absolute inset-x-0 top-0` and transparent: every first section of a page starts at y = 0 and carries the header height (106px desktop, 73px phones) inside its own top padding, so the hero band runs behind the bar.
- Two-column splits (copy and mockup or photo) appear from 1200px with explicit column widths per section (for example `554px minmax(0,605px)` for the job-stats split, `20.5625rem minmax(0,33.1875rem)` between 810 and 1199px in the phone hero); card grids are 3 columns (features, testimonials, stories), 4 columns (plans, figures) and 2 (pricing duo).

## Breakpoints

Mobile-first `min-width` queries, the same as the design's own breakpoints:

| Name | Query | Used for |
| --- | --- | --- |
| tablet | `min-width: 810px` | type steps up, card grids go to 2–3 columns, stat rows go horizontal, the comparison table appears |
| desktop | `min-width: 1200px` | two-column splits, full type scale (110/72/80px headings), 4-column plan grid |
| header | `min-width: 1024px` (`lg`) | desktop nav and morphing panel; below it the burger and right drawer |
| small | `min-width: 640px` (`sm`) | the header button shows in the bar |
| other | `min-width: 480px`, `min-width: 1000px`, `max-width: 809px`, `max-width: 1199px` | single tweaks inside the hero phone, mockup scale and the comparison table |

## Type scale

- One family: Inter Variable (`@fontsource-variable/inter` 5.3.0, OFL-1.1), held by `--font-display` (headings) and `--font-sans` (body), stack `"Inter Variable", "Inter", ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`.

| Role | Size (phone → 810px → 1200px) | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- |
| Hero h1 (landing) | `3.25rem` → `4.75rem` → `6.875rem` (110px) | 700 | 1 | -0.036em (-4px at 110px) |
| Inner-page h1 | `2.625rem` → `3.875rem` → `5rem` (80px) | 700 | 1.1 | -0.04em |
| Section h2 | `2.25rem`–`2.625rem` → `3.5rem` → `4.5rem` (72px) | 700 | 1.2 | -0.042em (-3px) |
| 404 figure | `10.375rem` → `18rem` → `24rem` | 500 | 1 | -0.05em |
| Figures (stats) | `2.625rem` → `3.875rem` → `4.5rem` | 700 | 1.2 | -0.042em |
| Card title | `1.25rem` → `1.5rem` | 600 | 1.3 | -0.03125rem |
| Lead text | `1.125rem` | 400 | 1.7 | -0.01875rem |
| Body | `1rem` | 400–500 | 1.6 | -0.01875rem |
| Eyebrow | `0.875rem` | 600 | 1.6 | -0.01875rem, accent colour |
| Button | `1rem` | 600 | 1.6 | -0.019em |
| Mockup captions | `0.5rem`–`0.6875rem` | 400–600 | 1.3–1.5 | inherited |

- Gradient headings: `background-image: linear-gradient(282deg, var(--color-heading-to) 0%, var(--color-heading-from) 100%)` with `background-clip: text` and transparent text (on purple bands a white-to-lavender version mixed from `--color-accent-ink` and `--color-accent`). Multi-line headings are arrays of lines, one `span` per line.

## Spacing

- Section padding (top / bottom) at 1440: 140–150px for the big splits (`8.75rem`, `8.4375rem`), 110–120px for features, pricing and testimonials, 100px for bands (`6.25rem`); phones `3.75rem` (60px), first sections add the header height.
- Heading → text `1.5rem`–`2rem`; text → button `2.5rem`; head block → cards `3.75rem`–`5rem`; card padding `1.5rem`–`2.5rem`; grid gaps `1.875rem` (30px) for cards, `2.5rem`–`7.5rem` between split columns.

## Colour roles

| Token | Value | Role |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | page, cards on grey bands |
| `--color-hero` | `#f3f7fa` | hero band (landing, product) |
| `--color-surface` | `#f5f7f9` | grey bands (pricing duo, job stats, stories, story body), cards on white |
| `--color-surface-2` | `#eceff3` | tiles inside mockups, form field fill, photo slots |
| `--color-line` | `#e6e9ee` | table rows, footer rule, form field border, dividers |
| `--color-ink` | `#0c1523` | text; dark menu panel; dark buttons on purple |
| `--color-ink-strong` | `#070b18` | nav text |
| `--color-ink-muted` | `#3b4147` | secondary text |
| `--color-ink-soft` | `#626a75` | mockup captions, excluded plan features |
| `--color-accent` | `#4c3cff` | buttons, eyebrows, stats band, app call to action, featured plan, purple figures |
| `--color-accent-ink` | `#ffffff` | text on the accent |
| `--color-accent-light` | `#b4adff` | accent text and focus on the dark menu |
| `--color-accent-soft` | `#edebff` | icon tints, badges |
| `--color-success` | `#2bd38b` | balance cards, check dots, progress bars (graphics only) |
| `--color-success-ink` | `#0b7a4b` | green amounts in mockups |
| `--color-danger` | `#d14343` | negative amounts, crosses, form errors |
| `--color-star` | `#f5a524` | rating stars |
| `--color-heading-from` / `--color-heading-to` | `#0c0f23` / `#6a6d85` | the heading gradient |

## Radii and shadows

- `--radius-button` 12px (buttons, inputs), `--radius-card` 10px (cards, tiles), `--radius-panel` 20px (grey panels, photos, mockup frames), `--radius-pill` 999px (avatars, dots, badges); phone mockups use their own 2.5–3rem frame radii as written in the sections.
- No shadows anywhere and no borders on cards, panels, menus or floating mockup cards: surfaces are separated by tone (white on grey, grey on white, purple for the featured plan). Form fields keep a 1px `--color-line` border and an accent focus ring; table rows and the footer use 1px rules.

## Component states

- Buttons: accent fill, white text; hover 12% darker (`color-mix(in srgb, accent 88%, #000)`) and a 2px lift, the arrow nudges 3px; focus 2px accent outline offset 3px. On purple bands: ink or white buttons.
- Links: hover to 70% opacity (nav) or accent colour (footer, sidebar).
- Accordion rows: `aria-expanded`, the chevron rotates 180deg, the panel opens with a `grid-template-rows` 0fr → 1fr transition.
- Form fields: grey fill, muted border, accent focus ring; invalid fields get a danger border and an inline message; a successful (demo) submit shows a line saying nothing was sent.
- Cards with photos: the photo zooms to 1.03 on hover (off with reduced motion).

## Motion

- Entrances (`SectionMotion.tsx` + `motion-classes.ts` in each section): elements marked `data-enter` start hidden once the island runs and appear when 12% inside the viewport: `rise` fades in from 60px lower, `fromLeft` / `fromRight` from 60px to the side, `fade` in place; opacity 0.7s and translate 0.9s on `cubic-bezier(0.22, 1, 0.36, 1)`, siblings in a `data-stagger` group 90ms apart. First sections hydrate `client:load`, so their entrance plays on load.
- Count-ups (`CountUp.tsx`) on the stats band, the stories figures and the story figures: from 0 to the value in the HTML when scrolled into view; screen readers read the final value.
- Floating cards in the hero phone drift gently (CSS keyframes, `motion-reduce:animate-none`).
- Menu: Stripe-style morphing panel (0.34s), drawer slides in from the right (0.4s).
- With `prefers-reduced-motion: reduce`, without JavaScript, or in automated browsers, everything shows in its final place.

## Responsive behaviour

- Phones (below 810px): one column; heroes and section heads centred where the design centres them; mockups sit above or below their copy, scaled with CSS `zoom` where they are wider than the screen; plan and story cards stack; the comparison table becomes one small table per plan.
- 810–1199px: two- and three-column card grids, larger type, splits still stacked (except the phone hero).
- From 1200px: the full desktop layout.

## Image treatment

- Photos are hotlinked Unsplash photos (`src/data/photos.ts`): `url(key, w, h)` returns a 2x crop (`fit=crop`), `face(key, size)` a square face crop for round avatars. They render as plain `img` elements with width, height and alt, `object-cover`, radius `--radius-panel` or round; lazy below the fold.
- A decorative white play disc (80px, accent triangle) sits on the bills photo; there is no video.
- Without a photo prop every section draws a neutral `--color-surface-2` slot with a small image glyph.

## Assets

- No image files ship except `public/favicon.svg` (the Zippy mark) and `public/og-default.png` (the social image, rendered from the landing hero). Logos, icons, store glyphs, chips and mockups are inline SVG or HTML.
- Pages and their photos: landing page (bills photo `lounge`, phone-and-wall photo `phoneWall`, avatars `tee`, `glasses`, `beardBlue`, `curly`), Product (dashboard and mockup avatars, quote portrait `greyBackdrop`), Pricing (no photos), Stories and story pages (author avatars, the team photo `teamTable`), 404 (none). Credits in `PHOTO-CREDITS.md`.
