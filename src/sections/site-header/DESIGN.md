# Site header — design spec

Section `site-header` of the Zippy template. Entry `SiteHeader.astro`; helper files `Logo.astro` (the built-in mark
and wordmark), `content.ts` (menu types and the sample menu), `variants.ts` (literal class maps: tones, active link
tones, focus rings and the dark menu panel), `HeaderMenu.tsx` and `use-header-menu.ts` (the menu React island). Root
`[data-section="zippy-site-header"]` (a `header`). Styling is Tailwind utility classes only, plus one CSS `@keyframes`
in the component's `<style>` (`zippy-site-header-sub`); every colour, font and radius reads a theme token with the
fallback listed below, so the section renders with zero setup. Sizes are in rem (1rem = 16px) unless stated. The
section places no product mockups.

## Structure

1. `header` (root): `absolute inset-x-0 top-0 z-40 bg-transparent`, laid over the top of the first section of the page
   (which carries the header height in its own top padding); text colour from `headerTone[tone]`.
2. `HeaderMenu` island (`client:load`): a `display: contents` div around everything below, so it adds no box.
3. Bar `div`: `relative mx-auto flex items-center`, `w-[min(78.75rem,100%_-_2.5rem)]`; from 1024px a three-column grid
   `lg:grid-cols-[1fr_auto_1fr]` (logo left, nav centred, actions right).
4. Brand link (`aria-label` "<brand> home"): the logo `img` (`logoSrc`, height 32) or `Logo.astro`: a 33 × 33 `svg`
   (viewBox 32 × 32: accent `rect` with `rx="8"`, a white double-zigzag path, stroke width 2.4, round caps and joins)
   and the lowercase brand name.
5. Desktop `nav` (`aria-label` "Main", `data-nav`, `hidden lg:block`): a `ul` with one `li` per nav item. An item with
   `children` or `mega` is a trigger `button` (`aria-expanded`, `aria-controls`, `data-trigger`, `data-top-link`,
   `group/link`) with a 12 × 12 chevron; a plain item is an `a` (`data-top-link`, `aria-current="page"` on the current
   path).
6. Panel holder `div` (`data-dd`, `group/dd`) after the list: ONE shared morphing panel. Its surface `div` (`data-bg`,
   `menuPanel`: `--color-ink` fill, white text, no shadow) holds one panel `div` per item (`data-panel`,
   `role="region"`, `aria-label` "<label> menu"): a mega menu is a grid of link columns (`style="--cols:N"`, an empty
   column title keeps its space so the column continues the one before); a dropdown is a list of rows with an
   optional nested list (`data-sub`, `hidden`).
7. Actions `div` (`group/actions`, `relative z-3`): the burger `button` first in the DOM (`data-burger`,
   `group/burger`, drawn last with `order-3`, three bars), then the CTA link (when `cta` is not null), coloured by
   `ctaTone[tone]`.
8. Backdrop `div` (`data-backdrop`) and drawer `div` (`data-drawer`), both `hidden`, below 1024px only: a visually
   hidden close `button` (`data-close`, `tabindex="-1"`), a `nav` (`aria-label` "Mobile") with one row per item (a
   link plus a `data-acc` toggle and an accordion `div` for items with links), and a drawer copy of the CTA in the
   light tone.

## Measurements

| Element | Value |
| --- | --- |
| Header | `padding-top: 0.625rem` from 1024px (`lg:pt-2.5`), 0 below |
| Bar | `width: min(78.75rem, 100% - 2.5rem)`, min height `4.5625rem` (73px), `6rem` (96px) from 1024px; gap `1rem`, `2rem` from 1024px |
| Brand | mark `2.0625rem` square, gap `0.625rem`; logo image height 32 |
| Nav list | flex, gap `1.875rem` (30px) |
| Nav link | inline-flex, gap `0.375rem`, `padding-block: 0.75rem`; trigger buttons `padding-inline: 0` |
| CTA | min height `3.5rem` (56px), padding `0 1.125rem`, radius `--radius-button` (12px); shown from 640px |
| Burger | `2.75rem` square, grid gap `6px`; three bars `1.375rem` × `2px`, radius `2px` |
| Panel holder | absolute, `top: 100%`, `left: 0`, `padding-top: 0.75rem` |
| Morphing surface | `width: var(--w, 360px)`, `height: var(--h, 200px)`, radius `1rem`, `overflow: hidden`, `transform: translateX(var(--x, 0px))` |
| Mega panel | grid `repeat(var(--cols, 3), max-content)`, column gap `1rem`, padding `1rem 1rem 0.875rem 0.5rem` |
| Mega column title | margin `0.25rem 0 0.5rem 0.75rem` |
| Mega link | min width `9rem`, padding `0.5rem 0.75rem`, bottom margin `0.125rem`, radius `0.75rem`, no wrapping |
| Dropdown | padding `0.75rem`; list width `17rem`; row padding `0.75rem`, gap `0.75rem`, radius `0.75rem`; nested list width `13rem`, `margin-left: 0.75rem`, padding `0.75rem`, left rule white at 18% over the panel |
| Drawer | fixed, `inset: 0 0 0 auto`, `width: min(23rem, 88vw)`, `height: 100dvh`, padding `5rem 1.5rem 2rem` (top replaced by the island with the burger bottom plus 24px) |
| Drawer row | bottom rule `--color-line`; link padding `1rem 0`; toggle `2.75rem` square, radius `0.75rem`; sub-list `padding-left: 0.75rem`, `0.75rem` bottom when open; drawer CTA top margin `1.75rem` |
| Viewport clamp (island) | panel at most viewport width minus 32px, kept 16px inside the viewport |

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Wordmark | `--font-display` | `2.125rem` | 500 | 1 | -0.055em, lowercase |
| Nav link | `--font-sans` | `1rem` | 500 | 1.6 (links `leading-[1.7]`) | -0.019em |
| CTA | `--font-sans` | `1rem` | 600 | 1.6 | -0.019em |
| Mega column title | `--font-sans` | `0.8125rem` | 500 | 1.7 | 0.04em, uppercase |
| Mega link / dropdown label | `--font-sans` | `1rem` | 500 | 1.4 | inherited |
| Dropdown description | `--font-sans` | `0.875rem` | inherited | 1.45 | inherited |
| Drawer link | `--font-sans` | `1.125rem` | 500 | inherited | inherited |
| Drawer sub-link | `--font-sans` | `1rem` | 400 | inherited | inherited |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-ink-strong` | `#070b18` | bar text (light tone), burger bars, open-drawer burger bars, dark CTA hover |
| `--color-ink` | `#0c1523` | menu panel fill, dark-tone CTA, drawer text, backdrop tint base |
| `--color-ink-muted` | `#3b4147` | drawer sub-links |
| `--color-bg` | `#ffffff` | drawer surface |
| `--color-line` | `#e6e9ee` | drawer row rules |
| `--color-surface` | `#f5f7f9` | drawer toggle while open |
| `--color-accent` | `#4c3cff` | light-tone CTA, logo tile, focus ring, current drawer link |
| `--color-accent-ink` | `#ffffff` | CTA text, logo mark, dark-tone bar text and burger bars, menu text (mixed 68% into the panel for titles and descriptions, 10% for row hover, 18% for the nested rule) |
| `--color-accent-light` | `#b4adff` | hover, current and focus colour inside the dark menu |
| `--radius-button` | `12px` | CTA |
| `--font-display` | `"Inter Variable", "Inter", ui-sans-serif, system-ui, sans-serif` | wordmark |
| `--font-sans` | `"Inter Variable", "Inter", ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif` | everything else |

Set by the island at runtime: `--w`, `--h`, `--x` on the surface and `--from` on each panel.

## States and motion

Transitions use `cubic-bezier(0.22, 0.8, 0.24, 1)` unless stated, written as arbitrary `[transition:…]` utilities.

- Tones (`tone` prop): `light` = ink text and the purple CTA (hover 12% darker); `dark` (over a purple or dark hero) =
  white text, white burger bars and an ink CTA (hover `--color-ink-strong`).
- Nav link: hover fades to 70% opacity; the current section is underlined (2px, offset 6px); the trigger chevron
  rotates 180deg over 0.25s while open. CTA: hover lifts 2px (`transform 0.2s`), off with reduced motion.
- Morphing panel: the holder starts `opacity-0 invisible`, `translateY(8px) rotateX(-8deg)`; `data-state="open"`
  shows it (opacity 0.22s, transform 0.3s). Moving between triggers sets `data-animating`: the surface animates width,
  height and transform over 0.34s and panels slide 40px in the direction of travel. Hover opens at once; leaving
  closes after 160ms. Keyboard: arrows, Home/End, Tab into the panel, Escape returns focus to the trigger.
- Nested list enters with `zippy-site-header-sub` (0.3s, from opacity 0 and `translateX(-10px)`).
- Drawer: slides in from the right (`translateX(100%)` to none, 0.4s) over a backdrop tinted ink at 40%; the burger
  turns into a cross (bars move 8px and rotate ±45deg, the middle bar fades) and its label becomes "Close menu"; its
  bars turn ink over the white drawer. Focus moves to the burger, Tab loops through the drawer, Escape or a backdrop
  click closes it, crossing 1024px closes it. Drawer groups open with a `grid-template-rows` 0fr to 1fr transition of
  0.38s; closed groups are `inert`.
- `prefers-reduced-motion: reduce`: every transition and animation is off and panels do not slide.
- Island: `HeaderMenu.tsx` (`client:load`) calls `useHeaderMenu`, which finds the header with
  `closest('[data-section]')` and binds the panel and the drawer once; an AbortController removes every listener and
  timer on unmount. Without JavaScript the logo, plain links and CTA work; the panel and drawer stay closed.

## Assets

- No image files: the logo mark, chevrons and burger are inline SVG or spans. Optional `logoSrc` replaces the mark
  and wordmark with an image 32px high.
- Mockups: none.

## Responsive

- Below 640px: logo left, burger right; the CTA moves into the drawer; desktop nav hidden; bar 73px high.
- From 640px: the CTA shows in the bar.
- Below 1024px: the burger opens the drawer.
- From 1024px: three-column grid with the nav centred; burger, drawer and backdrop are hidden; bar 96px high plus the
  10px top padding (106px in all).
- The morphing panel is clamped to the viewport at every width and re-placed on resize.
