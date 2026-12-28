# Hi-Book

A community app where book lovers lend their physical books to each other, share what they read, and discover books through friends and an AI helper called Bloop.

Repo: https://github.com/annab-glitch/Hi-Book (branch `main`).

## Design system: Bloop

All Hi-Book UI uses the **Bloop Design System**.

- **Source of truth:** Figma [⭐️Bloop: Design System](https://www.figma.com/design/TQbjFP6x0l9bqOG2QFPGRB/%E2%AD%90%EF%B8%8FBloop--Design-System?node-id=1-1183).
- **Code:** [design-system/](design-system/). Read `design-system/README.md` first.

### Rules

1. Load `design-system/tokens.css`, then `design-system/components.css`, and give the page `class="bloop"`.
2. Use semantic tokens (`var(--text-secondary)`, `var(--bg-brand-solid)`…), never raw hex or primitive steps.
3. Use the existing classes for buttons (`.btn`, plus `.btn--rounded` for the pill shape), inputs (`.field` / `.input`) and radios (`.radio`). Don't restyle them per screen, and keep one button shape per screen.
4. Bricolage Grotesque Bold (`--font-display`) is only for headlines; Inter is for everything else; Lora (`--font-quote`) is only for book quotes. 14/20 is the default UI size.
5. Emerald (`--bg-brand-solid`) is for the main action and selection. Yellow is for one special action (`.btn--accent`, such as Borrow, always with brown text) and for reading progress (`--bg-progress`). The page background is `--bg-page`.
6. Keep text at 4.5:1 or better. Put inputs and error text on white, not on Linen.
7. Scope so far: tokens, Button, Input field and Radio. When a new component is needed, read its spec from the Figma main component first, then add it to `components.css`, the README and `index.html`.

## Screens

App screens live in [screens/](screens/), one HTML file plus one CSS file each, with images in `screens/assets/<screen>/`. Screen designs come from the Figma file [Design](https://www.figma.com/design/AUSjI9pwpzaNVth4A8S6A4/Design).

- **Home** (`screens/home-redesign.html`, Figma "Home (new)" node 2020:1835): the live Home, a 430px mobile frame with a fixed tab bar. Its colours and headline styles are in `home-theme.css`, loaded last. `home.html` is the first version.
- **Older versions and trial pages** load `screens/tokens-violet.css`, a frozen copy of the old violet tokens. New screens use `design-system/tokens.css`.
- **Preview:** serve the repo root (for example `python3 -m http.server 8791` from `Hi Book/`) and open `/screens/home-redesign.html`. Opened as a `file://` page in the browser pane, the stylesheets don't load.
