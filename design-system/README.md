# Bloop Design System

The design system for **Hi-Book**: a community app where book lovers lend physical books, share what they read, and find new ones through friends and Bloop, the AI helper.

- **Source of truth:** Figma [⭐️Bloop: Design System](https://www.figma.com/design/TQbjFP6x0l9bqOG2QFPGRB/%E2%AD%90%EF%B8%8FBloop--Design-System?node-id=1-1183). This folder is the code version, pulled 2026-12-19. If Figma changes, update this folder to match; don't let the two drift.
- **Files:**
  - [`tokens.css`](tokens.css): every token as a CSS variable, light and dark.
  - [`components.css`](components.css): Button, Input field, Radio.
  - [`index.html`](index.html): a live preview of all of it (open it in a browser and use the dark-mode toggle).

## Using it

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Lora:wght@400;500;600;700&display=swap" rel="stylesheet" />
<link rel="stylesheet" href="design-system/tokens.css" />
<link rel="stylesheet" href="design-system/components.css" />

<body class="bloop">
  <button class="btn btn--primary btn--md"><span class="btn__label">Borrow book</span></button>
</body>
```

Dark mode: set `data-theme="dark"` on `<html>` (or on any container).

## Principles

1. **Warm and calm.** Surfaces are paper-like Linen and white, and text is Charcoal ink, a warm near-black. Hi-Book should feel like a bookshop, not a dashboard.
2. **One colour means action.** Bloop violet (`--bg-brand-solid`, brand 600 `#453690`) is for the primary action and selected states. Don't use it for decoration.
3. **Yellow is a supporting accent** (`--secondary`). Use it for highlights and delight, never for primary actions.
4. **Semantic tokens only.** In UI code use `--text-*`, `--fg-*`, `--bg-*` and `--border-*`. The primitives (`--charcoal-500`, `--brand-600`…) only exist to feed them. Never write raw hex.

## Colour

### Primitive scales (12 steps: 25–950)

| Scale | Role | Key step |
|---|---|---|
| `brand` | Bloop violet: actions, selection, focus (25–100 are light violet tints) | 600 `#453690` |
| `charcoal` | Warm ink for text, icons and borders | 800 `#2a2520` |
| `linen` | Warm paper surfaces | 200 `#f7f1ea` |
| `yellow` | Secondary accent | 400 `#fbbf24` |
| `error` / `warning` / `success` | Status | 600 |
| `gray` / `gray-dark` | Cool neutrals: disabled, placeholder, and the whole dark theme | — |

### Semantic roles

| Need | Token |
|---|---|
| Page background | `--bg-primary` (white) |
| Warm section / app canvas | `--bg-secondary` (linen 200) |
| Hover on a light surface | `--bg-primary-hover` (linen 50) |
| Selected / active row | `--bg-active` (linen 300) |
| Primary action fill | `--bg-brand-solid`, hover `--bg-brand-solid-hover` |
| Light brand tint | `--bg-brand-primary` |
| Headings, body | `--text-primary` |
| Labels, secondary buttons | `--text-secondary` |
| Hints, supporting text | `--text-tertiary` |
| Meta, timestamps | `--text-quaternary` |
| Placeholder | `--text-placeholder` |
| Links, brand text | `--text-brand-secondary` |
| Default border | `--border-primary`; dividers `--border-secondary` |
| Focus | `--ring` (2px gap + 2px `--focus-ring`) |

### Contrast (WCAG, measured)

| Text token | on white | on linen 200 |
|---|---|---|
| `--text-primary` | 15.2 | 13.5 |
| `--text-secondary` | 12.3 | 11.0 |
| `--text-tertiary` | 8.2 | 7.3 |
| `--text-quaternary` | 6.0 | 5.3 |
| `--text-placeholder` | 4.6 | **4.1** |
| `--text-error-primary` | 4.8 | **4.3** |
| `--text-success-primary` (700) | 5.7 | 5.1 |
| `--text-warning-primary` (700) | 5.4 | 4.8 |
| white on `--bg-brand-solid` | 9.6 | — |

Placeholder and error text drop under 4.5:1 on Linen, so **put inputs and error messages on white** (`--bg-primary`), which is what the input component does anyway.

## Typography

- **Lora** (`--font-display`) for display headings only: screen titles, book titles in hero moments, section headings.
- **Inter** (`--font-body`) for everything else. `14/20` (`--font-size-sm`) is the main UI size, and `16/24` is used in inputs and long reading text.

| Style | Size / line height | Tracking |
|---|---|---|
| Display 2xl | 36 / 50 | -2% |
| Display xl | 34 / 46 | -2% |
| Display lg | 32 / 42 | -2% |
| Display md | 28 / 36 | -2% |
| Display sm | 24 / 32 | 0 |
| Display xs | 20 / 30 | 0 |
| Text xl | 20 / 30 | 0 |
| Text lg | 18 / 28 | 0 |
| Text md | 16 / 24 | 0 |
| Text sm | 14 / 20 | 0 |
| Text xs | 12 / 18 | 0 |
| Text xxs | 10 / 14 | 0 |

Weights: Regular 400, Medium 500 (labels), Semibold 600 (buttons, display), Bold 700.

## Spacing, radius, size

- **Spacing** is on a 4px base: `xxs 2, xs 4, sm 6, md 8, lg 12, xl 16, 2xl 20, 3xl 24, 4xl 32, 5xl 40, 6xl 48, 7xl 64, 8xl 80, 9xl 96, 10xl 128, 11xl 160`.
- **Radius:** `xs 4, sm 6, md 8` (buttons, inputs), `lg 10, xl 12, 2xl 16` (cards), `3xl 20, 4xl 24, full`.
- **Control heights:** buttons sm 36 / md 40 / lg 44 / xl 48; inputs sm 40 / md 44.
- **Button shape:** 8px by default, or `full` with `btn--rounded`.
- **Container:** max 1280px, side padding 16px on mobile and 32px on desktop. Keep paragraphs to 720px.
- **Shadows:** `--shadow-xs` … `--shadow-3xl`. Buttons use `--shadow-xs-skeuomorphic`. Shadows go away in dark mode, as in Figma.

## Components

### Button

`.btn` + a hierarchy + a size.

| Hierarchy | Class | Use |
|---|---|---|
| Primary | `btn--primary` | The one main action on a screen ("Borrow book") |
| Secondary | `btn--secondary` | Alternatives next to a primary ("Save for later") |
| Tertiary | `btn--tertiary` | Low-emphasis actions in toolbars and cards |
| Link | `btn--link` | Inline brand-coloured actions |
| Link gray | `btn--link-gray` | Inline quiet actions ("Cancel") |

- **Sizes:** `btn--sm` 36, `btn--md` 40 (default), `btn--lg` 44, `btn--xl` 48. sm and md use 14px text; lg and xl use 16px.
- **Shape:** the default has 8px corners. Add `btn--rounded` for a pill with fully round ends. Height, padding, colours and states don't change, and an icon-only rounded button becomes a circle. Use one shape per screen, and don't mix 8px and pill buttons side by side. Link buttons ignore the modifier.
- **Icon only:** add `btn--icon-only` and an `aria-label`.
- **Label:** wrap the text in `<span class="btn__label">`. It adds Figma's 2px text padding, so the button is the same width as in Figma and the icon-to-text gap is 6px.
- **Icons** are 20px and pick up the right colour automatically (brand 300 on primary, charcoal 400 on secondary and tertiary).
- **Secondary border** uses `--button-secondary-border` (≈ `#e0ddd9`, halfway between Charcoal 100 and 50). It's a little lighter than `--border-primary`, which inputs keep. This is a code-only tweak for now; Figma's secondary button still uses `border-primary`.
- **Disabled:** use the `disabled` attribute.
- **Loading:** add `is-loading` and `aria-busy="true"`, then put `<span class="btn__spinner" aria-hidden="true"></span>` before the label.
- **Focus:** a 4px brand ring on `:focus-visible`.

### Input field

```html
<div class="field">                       <!-- add field--error for errors -->
  <label class="field__label" for="email">Email <span class="field__required">*</span></label>
  <div class="input input--md">            <!-- input--sm = 40px, input--md = 44px -->
    <svg>…</svg>                           <!-- optional 20px leading icon -->
    <input id="email" placeholder="olivia@hibook.app" />
  </div>
  <p class="field__hint">Hint or error message</p>
</div>
```

- Input text is always 16px (this also stops iOS from zooming in).
- **Focus:** a 2px brand border. **Error:** the border turns `--border-error-subtle`, or `--border-error` while focused, and the hint turns red. Set `aria-invalid="true"` and connect the hint with `aria-describedby`.
- **Disabled:** disable the `<input>`; the wrapper restyles itself.

### Radio

```html
<fieldset class="radio-group">
  <legend>Reading status</legend>
  <label class="radio radio--sm">          <!-- radio--sm = 16px, radio--md = 20px -->
    <input type="radio" name="status" checked />
    <span class="radio__text">
      <span class="radio__label">Reading now</span>
      <span class="radio__hint">Optional supporting line</span>
    </span>
  </label>
</fieldset>
```

- The checked state is a `--bg-brand-solid` circle with a white dot (6px on sm, 8px on md).
- It uses a native `<input type="radio">`, so arrow keys and screen readers work without extra code.

## Differences from the Figma source

- **Brand 25–100 were cool indigo** (`#f5f4ff`, `#eef2ff`, `#e0e7ff`, hue ≈226°) while brand 200–950 are violet (≈249°). **Fixed in Figma and code** (2026-12-19) with violet tints at the same lightness: `#f6f5fe`, `#f0edfd`, `#e3defb`.
- **Cool gray is mixed with warm Charcoal.** Disabled, placeholder and `bg-primary-solid` still use the cool Gray scale. Moving them onto Charcoal would make the palette consistent.
