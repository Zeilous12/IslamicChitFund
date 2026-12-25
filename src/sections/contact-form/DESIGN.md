# Contact form — design spec

Section `contact-form` of the Zippy template. Entry `ContactForm.astro`; helper files `content.ts` (the `FormCopy` type and sample copy), `DemoForm.tsx` + `use-demo-form.ts` (the demo form island) and the motion kit `SectionMotion.tsx`, `use-section-motion.ts`, `motion-classes.ts`, `reveal.ts`. Root `[data-section="zippy-contact-form"]` (a `section`, optional `id`; the home page passes `contact` for the `/#contact` link). Styling is Tailwind utility classes only; every colour, font and radius reads a theme token with the fallback listed below. Sizes are in rem (1rem = 16px).

## Structure

1. `section` (root): page background, centred text.
2. Inner `div`: `mx-auto w-[min(78.75rem,100%_-_3.75rem)]`.
3. Title wrapper `div` (entrance target) with the title (`h2` by default, `h1` optional): `inline-block`, gradient fill clipped to the text, one block `span` per line.
4. Optional text `p` (entrance target; hidden when `text` is empty).
5. `form` (entrance target, `method="post"`, `action` prop, default `#contact`): a grid, two columns from 810px.
   - Name and Email: each a `div` with a visually hidden `label`, an `input` (`data-field`, `required`, `autocomplete`, `aria-describedby` to its error line) and a hidden error `p` (`data-error`);
   - Message: full-width `div` with hidden label, `textarea` (`data-min="10"`) and error line;
   - full-width submit `button`;
   - full-width `div role="status"` holding the hidden success `p` (`data-success`).
6. `SectionMotion` (`client:idle`) and `DemoForm` (`client:idle`) islands as the last children.

## Measurements

| Element | Value |
| --- | --- |
| Container | `min(78.75rem, 100% - 3.75rem)`, centred |
| Section padding | `3.75rem 0 5.625rem`; `5rem 0 6.9375rem` from 810px |
| Title | `padding-bottom: 0.06em` |
| Text | top margin `0.75rem`, max width `43.3125rem`, centred |
| Form | top margin `1.9375rem` (`2.5625rem` from 810px); max width `18.75rem` (`30.625rem` from 810px); gap `0.9375rem` |
| Field | padding `0.875rem`, radius `0.5rem`, 1px border |
| Message box | height `6.125rem` (`9.6875rem` from 810px), vertical resize |
| Button | min height `3.25rem`, full width, padding `0 0.9375rem`, radius `0.5rem` |
| Error line | top margin `0.375rem` |
| Success line | padding `0.75rem 1rem`, radius `0.5rem` |

## Type

| Role | Family | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- | --- |
| Title | `--font-display` | 3.25rem; 4.5rem from 810px; 5rem from 1200px | 700 | 1.06 | -0.05em |
| Text | `--font-sans` | 1.125rem | 400 | 1.7 | -0.01875rem |
| Field and placeholder | inherited (`--font-sans`) | 1rem | 400 | 1.4 | inherited |
| Button | inherited | 1rem | 600 | 1.4 | inherited |
| Error line | inherited | 0.875rem | 400 | 1.4 | inherited |
| Success line | inherited | 1rem | 500 | 1.5 | inherited |

## Tokens used

| Token | Fallback | Role here |
| --- | --- | --- |
| `--color-bg` | `#ffffff` | section background |
| `--color-ink` | `#0c1523` | field text, success text |
| `--color-ink-muted` | `#3b4147` | text |
| `--color-ink-soft` | `#626a75` | placeholders |
| `--color-surface-2` | `#eceff3` | field fill |
| `--color-line` | `#e6e9ee` | field border (muted) |
| `--color-accent` | `#4c3cff` | button, field focus border and outline |
| `--color-accent-ink` | `#ffffff` | button text |
| `--color-accent-soft` | `#edebff` | success line fill |
| `--color-danger` | `#d14343` | invalid field border, error lines |
| `--color-heading-from` / `--color-heading-to` | `#0c0f23` / `#6a6d85` | title gradient (282deg, `to` at 0%, `from` at 100%) |
| `--font-sans` / `--font-display` | `ui-sans-serif, system-ui, sans-serif` | see Type |

## States and motion

- Demo form (`DemoForm.tsx` + `use-demo-form.ts`, `client:idle`): sets `noValidate` and handles submit without sending anything. Every `[data-field]` must be filled; the email must look like an address; the message needs 10 characters. Invalid fields get `aria-invalid="true"` (danger border) and their error line shows; focus moves to the first invalid field. A valid submit resets the form and shows the success line inside the `role="status"` live region. Typing hides the success line and re-checks a field that was invalid.
- Without JavaScript the browser validates the `required` fields and posts the form to `action`.
- Field focus-visible: accent border plus 2px accent outline, offset 2px. Button: hover lifts `0.125rem` and darkens to 88% accent mixed with black (`transition-[translate,background-color] duration-200`, `cubic-bezier(0.22, 1, 0.36, 1)`); focus-visible 2px accent outline, offset 3px; `motion-reduce:` removes the transition and the lift.
- Entrance (`SectionMotion.tsx`, `client:idle`, `data-stagger="contact"`): title, text and form rise 60px and fade in (opacity 0.7s, translate 0.9s, 90ms per step). Without JavaScript, with reduced motion and in automated browsers everything shows in place.

## Assets

- No image files.

## Responsive

- Below 810px: one column, form `18.75rem` wide, message box `6.125rem`; title 3.25rem; padding `3.75rem 0 5.625rem`.
- From 810px: name and email side by side, form `30.625rem` wide, message box `9.6875rem`; title 4.5rem; padding `5rem 0 6.9375rem`.
- From 1200px: title 5rem.
