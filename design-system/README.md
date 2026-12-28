# Bloop Design System

The design system for **Hi-Book**: a community app where book lovers lend physical books, share what they read, and find new ones through friends and Bloop, the AI helper.

- **Source of truth:** Figma [⭐️Bloop: Design System](https://www.figma.com/design/TQbjFP6x0l9bqOG2QFPGRB/%E2%AD%90%EF%B8%8FBloop--Design-System?node-id=1-1183). This folder is the code version, pulled 2026-12-28. If Figma changes, update this folder to match; don't let the two drift.
- **Files:**
  - [`tokens.css`](tokens.css): every token as a CSS variable, light and dark.
  - [`components.css`](components.css): Button (with the yellow accent), Input field, Radio.
  - [`index.html`](index.html): a live preview of all of it (open it in a browser and use the dark-mode toggle).

## Using it

```html
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,700&family=Inter:wght@400;500;600;700&family=Lora:wght@400&display=swap" rel="stylesheet" />
<link rel="stylesheet" href="design-system/tokens.css" />
<link rel="stylesheet" href="design-system/components.css" />

<body class="bloop">
  <button class="btn btn--primary btn--md"><span class="btn__label">Borrow book</span></button>
</body>
```

Dark mode: set `data-theme="dark"` on `<html>` (or on any container).

## Principles

1. **Fresh and calm.** The page is a warm off-white (`--bg-page`), cards are white, and text is near-black ink.
2. **One colour means action.** Emerald (`--bg-brand-solid`, emerald 700 `#0f5a45`) is for the primary action and selected states.
3. **Yellow is for one special action** (`btn--accent`, such as Borrow on a banner) and for reading progress (`--bg-progress`). Don't use it for ordinary buttons.
4. **Semantic tokens only.** In UI code use `--text-*`, `--fg-*`, `--bg-*` and `--border-*`. The primitives (`--ink-600`, `--emerald-700`…) only exist to feed them. Never write raw hex.

## Colour

### Primitive scales

New brand scales have 10 steps (50–900); the others have 12 (25–950).

| Scale | Role | Key step |
|---|---|---|
| `emerald` | Brand: actions, selection, focus | 700 `#0f5a45` |
| `ink` | Text and icons | 900 `#1a1a1a` |
| `amber` | Accent button | 400 `#ffbf00` |
| `bus-yellow` | Progress | 400 `#ffc533` |
| `floral-white` | Page background | 50 `#fdfbf3` |
| `pale-blue` | Blue banner | 200 `#d6e3f8` |
| `jade` | Green banner | 400 `#48c7a6` |
| `evergreen` / `mint` / `powder` | Supporting shades for illustrations and details | 900 / 400 / 300 |
| `linen` | Warm surfaces, hover | 200 `#f7f1ea` |
| `charcoal` | Borders only | 100 `#d4d0cb` |
| `yellow` | `--secondary` highlights | 400 `#fbbf24` |
| `error` / `warning` / `success` | Status | 600 |
| `gray` / `gray-dark` | Cool neutrals: disabled, placeholder, and the whole dark theme | — |

### Semantic roles

| Need | Token |
|---|---|
| Page background | `--bg-page` (floral white) |
| Cards, inputs | `--bg-primary` (white) |
| Warm section | `--bg-secondary` (linen 200) |
| Hover on a light surface | `--bg-primary-hover` (linen 50) |
| Selected / active row | `--bg-active` (linen 300) |
| Primary action fill | `--bg-brand-solid`, hover `--bg-brand-solid-hover` |
| Light brand tint | `--bg-brand-primary` |
| Accent action fill | `--bg-accent-solid`, hover `--bg-accent-solid-hover`, text `--text-on-accent` |
| Progress fill | `--bg-progress` |
| Banners | `--bg-banner-blue`, `--bg-banner-green` |
| Headings, body | `--text-primary` |
| Labels, secondary buttons | `--text-secondary` |
| Hints, supporting text | `--text-tertiary` |
| Meta, timestamps | `--text-quaternary` |
| Placeholder | `--text-placeholder` |
| Links, brand text | `--text-brand-secondary` |
| Default border | `--border-primary`; dividers `--border-secondary` |
| Focus | `--ring` (2px gap + 2px `--focus-ring`) |

### Contrast (WCAG, measured)

| Text token | on white | on page | on linen 200 |
|---|---|---|---|
| `--text-primary` | 17.4 | 16.8 | 15.5 |
| `--text-secondary` | 13.4 | 12.9 | 11.9 |
| `--text-tertiary` | 8.6 | 8.3 | 7.7 |
| `--text-quaternary` | 6.2 | 6.0 | 5.5 |
| `--text-placeholder` | 4.6 | **4.4** | **4.1** |
| `--text-error-primary` | 4.8 | 4.7 | **4.3** |
| `--text-success-primary` | 5.7 | 5.5 | 5.1 |
| `--text-warning-primary` | 5.4 | 5.2 | 4.8 |

White on `--bg-brand-solid` is 8.2. `--text-on-accent` (brown, amber 900 `#502303`) on the yellow button is 8.0 (5.4 on hover); never put white or black text on yellow buttons.

Placeholder text drops under 4.5:1 on the page colour and on Linen, and error text does on Linen, so **put inputs and error messages on white** (`--bg-primary`), which is what the input component does anyway.

## Typography

- **Bricolage Grotesque Bold** (`--font-display`, weight 700) for headlines: greeting, screen, section and banner titles.
- **Inter** (`--font-body`) for everything else. `14/20` (`--font-size-sm`) is the main UI size, and `16/24` is used in inputs and long reading text.
- **Lora** (`--font-quote`) only for quotes from books.

| Style | Size / line height | Tracking |
|---|---|---|
| Display 2xl (greeting) | 42 / 44 | -3.5% |
| Display xl | 34 / 36 | -3.5% |
| Display lg (main banner) | 30 / 31 | -3.5% |
| Display md (small phones) | 27 / 29 | -3.5% |
| Display sm (section titles) | 25 / 32, or 25 / 27 tight on two lines | -3.5% |
| Display xs | 20 / 26 | -3.5% |
| Number (Inter Semibold) | 24 / 28 | -2% |
| Quote (Lora Regular) | 16 / 24 | 0 |
| Text xl | 20 / 30 | 0 |
| Text lg | 18 / 28 | 0 |
| Text md | 16 / 24 | 0 |
| Text sm | 14 / 20 | 0 |
| Text xs | 12 / 18 | 0 |
| Text xxs | 10 / 14 | 0 |

Weights: Regular 400, Medium 500 (labels), Semibold 600 (buttons, numbers), Bold 700 (display).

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
| Accent | `btn--accent` | One special action on a coloured banner ("Borrow"), yellow with a soft white edge |
| Secondary | `btn--secondary` | Alternatives next to a primary ("Save for later") |
| Tertiary | `btn--tertiary` | Low-emphasis actions in toolbars and cards |
| Link | `btn--link` | Inline brand-coloured actions |
| Link gray | `btn--link-gray` | Inline quiet actions ("Cancel") |

- **Sizes:** `btn--sm` 36, `btn--md` 40 (default), `btn--lg` 44, `btn--xl` 48. sm and md use 14px text; lg and xl use 16px.
- **Shape:** the default has 8px corners. Add `btn--rounded` for a pill with fully round ends. Height, padding, colours and states don't change, and an icon-only rounded button becomes a circle. Use one shape per screen, and don't mix 8px and pill buttons side by side. Link buttons ignore the modifier.
- **Icon only:** add `btn--icon-only` and an `aria-label`.
- **Label:** wrap the text in `<span class="btn__label">`. It adds Figma's 2px text padding, so the button is the same width as in Figma and the icon-to-text gap is 6px.
- **Icons** are 20px and pick up the right colour automatically (emerald 300 on primary, amber 900 on accent, ink 500 on secondary and tertiary).
- **Secondary border** uses `--button-secondary-border` (≈ `#e0ddd9`, halfway between Charcoal 100 and 50). It's a little lighter than `--border-primary`, which inputs keep. This is a code-only tweak for now; Figma's secondary button still uses `border-primary`.
- **Disabled:** use the `disabled` attribute.
- **Loading:** add `is-loading` and `aria-busy="true"`, then put `<span class="btn__spinner" aria-hidden="true"></span>` before the label.
- **Focus:** a 4px brand ring on `:focus-visible`. Yellow buttons use a warm ring instead (`--ring-accent`, amber 700), never green.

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

- **Older screens** use `screens/tokens-violet.css`, a frozen copy of the violet tokens from before 2026-12-28. Don't use it for new work.
- **Two grays are in use.** Disabled, placeholder and `bg-primary-solid` still use the cool Gray scale. Moving them onto Ink would make the palette consistent.
