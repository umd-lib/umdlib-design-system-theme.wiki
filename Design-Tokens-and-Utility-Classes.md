This page is the reference for **Layer 2** — the semantic utility classes you apply in component Twig to express design intent. There are four namespaces: `c-*` (color), `t-*` (typography), `s-*` (spacing), and `ani-*`/`i-*` (animation and icons). Each one resolves to a Layer 1 [[Design Tokens|design token]] via `var()`, so you never write a raw value.

For how to combine these when building a component, see [[Building a Component]].

## `c-*` — Color

Color utilities map a **semantic role** to a primitive token. The naming is `c-{property}-{role}`, where role is `primary` / `secondary` / `tertiary`, plus `dark-*` (for use on dark backgrounds) and `interactive-*` (links/buttons, with `:hover`/`:focus` states). Values come from the [[Color]] palette.

### Content (text) color

| Class | Maps to | Use |
| --- | --- | --- |
| `c-content-primary` | `--black` | Default text and headings |
| `c-content-secondary` | `--dark-gray` | Body / supporting copy |
| `c-content-tertiary` | `--medium-gray` | Meta: dates, captions |
| `c-content-dark-primary` | `--white` | Primary text **on a dark surface** |
| `c-content-dark-secondary` | `--light-gray` | Muted text on a dark surface |
| `c-content-interactive-primary` | `--white` | Button/CTA text (with `c-bg-interactive-primary`) |
| `c-content-interactive-secondary` | `--black` → hover `--maryland-red` | |
| `c-content-interactive-tertiary` | `--maryland-red` | Branded accent text |

### Background color

| Class | Maps to | Use |
| --- | --- | --- |
| `c-bg-primary` | `--white` | Plain white surface |
| `c-bg-secondary` | `--lightest-gray` | Default card / panel surface |
| `c-bg-tertiary` | `--lighter-gray` | |
| `c-bg-dark-primary` | `--black` | Dark surface |
| `c-bg-dark-secondary` | `--darker-gray` | |
| `c-bg-interactive-primary` | `--maryland-red` → hover `--dark-red` | Buttons / CTAs |
| `c-bg-interactive-secondary` | `--lightest-gray` → hover `--dark-gray` | |
| `c-bg-interactive-dark-primary` | `--darker-gray` → hover `--light-gray` | |

### Border and underline

- **Border** — `c-border-primary` / `c-border-secondary` / `c-border-tertiary` (1px solid gray ramp) and `c-border-interactive-primary` (`--maryland-red`, red hover).
- **Underline** — `c-underline-primary` (red), `c-underline-secondary` (black), `c-underline-dark-primary` (light gray). These set a `linear-gradient` `background-image` that the `ani-underline` animation reveals on hover/focus.

## `t-*` — Typography

A type ramp. Each class sets `font-family`, `font-size`, `font-weight`, and `line-height` at once, and it applies to **both the element and its children** (via the `.t-x, .t-x *` selector pair) — so setting a type class on a wrapper tags everything inside it. The ramp scales up at the **768px** breakpoint. See [[Typography]] for the full table.

| Class | Font | Size (mobile → ≥768px) | Weight | Use |
| --- | --- | --- | --- | --- |
| `t-display` | Barlow Condensed | 3rem → 5rem, italic, uppercase | 700 | Display text — page hero **and** in-component display (e.g. a stat number) |
| `t-headline` | Interstate | 2rem → 3rem | 700 | **Page-level h1 only** — never inside a component |
| `t-title-large` | Interstate | 1.5rem → 2rem | 700 | |
| `t-title-medium` | Interstate | 1.125rem → 1.5rem | 700 | Card / section titles (the default title) |
| `t-title-small` | Interstate | 1rem → 1.125rem | 700 | |
| `t-body-large` | Interstate | 1.125rem → 1.5rem | 400 | |
| `t-body-medium` | Interstate | 1rem → 1.125rem | 400 | |
| `t-body-small` | Interstate | 1rem | 400 | The workhorse body / card / list text |
| `t-interactive` | Interstate | 1rem → 1.125rem | 700 | Links / buttons |
| `t-label` | Interstate | 0.875rem | 400 | Dates, captions, meta |
| `t-eyebrow` | Interstate | 0.875rem, uppercase | 700 | Eyebrows / kickers |

Modifiers stack on top: `t-uppercase`, `t-italic`, `t-bold` (all `!important` overrides). Use them for emphasis on top of a ramp slot — never as a substitute for choosing the right slot.

## `s-*` — Spacing

Spacing utilities map to the `--space-*` scale and **bump up one or two steps at 768px / 1024px / 1440px**, so a single class is responsive by design — you don't add media queries for spacing. See [[Spacing]] for the underlying scale. There are four families:

- **Box (padding)** — `s-box-{size}-{axis}`, size `small|medium|large`, axis `h` (`padding-inline`) / `v` (`padding-block`), with optional `-top` / `-bottom`. E.g. `s-box-medium-v` = `padding-block: --space-sm` → `--space-md` at 768px.
- **Page-level box** — `s-box-page-*` (large responsive gutters), plus `s-page-lock` (`max-width: 1680px`) and `s-center` (`margin: auto`). Together these build the centered, gutter-padded page shell.
- **Stack / inline** — `s-stack-{small|medium|large}` (`margin-bottom`, vertical rhythm) and `s-inline-{small|medium|large}` (`margin-right`, horizontal rhythm — rarely needed; prefer flex `gap`).
- **Component margins** — `s-margin-general-{small|medium|large}` (bottom margin between components on a page) and `s-margin-heading-{small|medium|large}` (top + bottom around standalone headings).

## `ani-*` and icon helpers

- `ani-default` — `transition: all 0.5s`.
- `ani-underline` — animated underline reveal on hover/focus; pairs with a `c-underline-*` class that supplies the gradient.
- `ani-bg-interactive` — transitions background/border/color for interactive surfaces.
- `ani-icon-interactive` — recolors SVG `path` fills on hover (with a `path#white` convention for two-tone icons).
- `i-*` (e.g. `i-chevron`) and `data-lucide` — icon glyph hooks. See [[Icon]].

## Buttons: the one ready-made base class

Buttons are the **single exception** to "compose from utilities." `base.css` ships a complete, finished button as a base class — do **not** rebuild it from `c-*`/`t-*`/`s-*`, and do **not** create a button component:

| Class | Result |
| --- | --- |
| `class="umd-lib button"` | Primary button — white text on Maryland red, with hover and `[disabled]` states |
| `class="umd-lib button secondary"` | Secondary button — outlined variant, with `[disabled]` states |

## House rule: no `border-radius`

The brand is **square-cornered**. `css/base.css` contains **zero** `border-radius` declarations, and neither should any component. Do not round buttons, cards, chips, images, or anything else — even elements that look like "pills" stay rectangular.
