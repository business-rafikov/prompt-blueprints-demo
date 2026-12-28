# HTML/CSS

**MUST:** follow the HTML standard of WHATWG, the CSS Recommendations of the W3C and WCAG 2.2 (`main/standards`, *Web*). Interface: `main/ui`.

## HTML

- Valid HTML, checked by a program (for example the Nu Html Checker or `html-validate`).
- Elements by meaning: `main`, `nav`, `header`, `article`, `button` for actions, `a` for addresses. **NEVER** a `div` with a click handler instead of a button.
- One `h1` per page, headings without gaps in the order. `lang` on the page and on parts in another language.
- Every field has a visible `label`, the fitting `type`, `inputmode` and `autocomplete`. Errors are connected with `aria-describedby`.
- Pictures: `alt` (empty for decoration), `width` and `height` against layout shifts, `srcset` and `sizes`, `loading="lazy"` only outside the first screen. The largest picture of the first screen gets `fetchpriority="high"`.
- Tables only for data, with `th` and `scope`.
- `dialog` and `popover` before own solutions, `details` before own accordions.
- No event attributes (`onclick`) and no inline scripts, because the content security policy forbids them. Scripts with `type="module"` or `defer`.

## CSS

- Layout with grid and flexbox, order of rules with `@layer`, components with container queries. No `float` or tables for layout.
- Colours, distances and fonts as custom properties in one place, for light and dark themes.
- Low specificity: classes, no identifiers, no `!important` except for documented utilities.
- Sizes of text in `rem`; page stays usable at 400 % zoom and 320 pixels width. Logical properties (`margin-inline`) for both directions of writing.
- `:focus-visible` is always recognizable; never `outline: none` without a replacement. Respect `prefers-reduced-motion`.
- Animate only `transform` and `opacity` if possible.
- Fonts: own server, WOFF2, few variants, `font-display: swap`.
- Stylelint with its standard rules.

## Frameworks and standard libraries

The rule for all of them: `coding/general-rules`, *Frameworks and libraries*.

| Name | Used for | Standard to keep |
|---|---|---|
| Tailwind CSS | Styles | [Documentation](https://tailwindcss.com/docs): own values in the theme, repeated groups as components, complete class names, never put together from parts |
| Bootstrap | Styles, components | [Documentation](https://getbootstrap.com/docs/): adapted by its variables, not by overwriting |
| Sass | Styles | [Documentation](https://sass-lang.com/documentation/): `@use`, not the old `@import`; first check whether CSS alone is sufficient |
| Web Components, Lit | Independent components | [Documentation](https://lit.dev/docs/) and the standards of WHATWG |
