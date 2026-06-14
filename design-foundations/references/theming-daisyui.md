# Theming — daisyUI semantic themes

daisyUI sits on top of Tailwind and replaces "pick every color yourself" with a small
set of **semantic tokens** (`primary`, `secondary`, `accent`, `neutral`,
`base-100/200/300`, `info`, `success`, `warning`, `error`) plus 35+ prebuilt themes.
Components reference the *role* (`btn-primary`, `bg-base-200`), so swapping a theme
re-skins the whole app. **daisyUI 5 targets Tailwind v4** (CSS `@plugin` install);
daisyUI 6 is expected in 2026 — detect the installed major before asserting syntax.

## Quick Pattern

**daisyUI 5 + Tailwind v4** — install the plugin and pick themes in the CSS entrypoint:

```css
/* app/assets/tailwind/application.css */
@import "tailwindcss";
@plugin "daisyui" {
  themes: light --default, dark --prefersdark;   /* enable built-in themes */
}
```

Then build UI from semantic classes:

```erb
<button class="btn btn-primary">Save</button>
<div class="card bg-base-100 text-base-content shadow">…</div>
```

A **custom brand theme** (still in CSS, v4 style):

```css
@plugin "daisyui/theme" {
  name: "brand";
  default: true;
  --color-primary: oklch(0.62 0.19 256);
  --color-base-100: oklch(1 0 0);
  --radius-box: 0.75rem;
}
```

> Install path varies by version. With `tailwindcss-rails` you typically add the
> daisyUI build CSS to `vendor/` and reference it, or run the Tailwind CLI with the
> plugin. Confirm the current install steps against the daisyUI + tailwindcss-rails
> docs for your versions rather than copying a blog verbatim.

## When to pick / not pick

- **Pick** daisyUI when you want a coherent palette and themeable components fast, with
  the least CSS to hand-write — great for dashboards, admin, MVPs.
- **Pick** it when you need **multiple switchable themes** out of the box.
- **Not** if you need pixel-exact bespoke branding on every element — daisyUI's
  opinions will fight you; raw Tailwind tokens ([tokens-tailwind-config.md](tokens-tailwind-config.md))
  give more control.
- **Not** if you're not on Tailwind at all → [css-variables.md](css-variables.md).

## Deep Dive

- **Semantic, not literal.** Use `bg-base-200`/`text-base-content`/`btn-primary`, never
  `bg-blue-500`. That indirection is what makes theme-swapping and dark mode free —
  every theme redefines the same role tokens.
- **`*-content` pairs are pre-balanced for contrast.** `primary` ↔ `primary-content`,
  `base-100` ↔ `base-content` are designed to pass contrast together. Stay on the pairs
  and most AA contrast comes for free (still verify — see
  [color-and-contrast.md](color-and-contrast.md)).
- **Theme switching** is just `data-theme` on `<html>` (or any subtree). Combine with a
  Stimulus controller to toggle/persist — see [dark-mode.md](dark-mode.md).
- **Scope themes per subtree.** `<div data-theme="dark">` themes only that block —
  handy for a dark hero on a light page.
- **Layer Tailwind tokens underneath.** daisyUI themes *are* CSS variables, so you can
  still add raw Tailwind utilities for spacing/typography and only lean on daisyUI for
  color/components.

## Common Pitfalls

- **Mixing literal Tailwind colors with daisyUI roles** → elements don't follow theme
  swaps; you get light controls on a dark theme. Commit to semantic classes in themed UI.
- **Enabling every built-in theme** ships a lot of CSS and a confusing switcher — enable
  only the themes you actually offer.
- **Assuming v4 `@plugin` syntax on a daisyUI 4 / Tailwind v3 app** (which uses
  `plugins: [require("daisyui")]` in JS config) → install fails. Detect the major.
- **Overriding `base-100` only** and forgetting `base-content` → text contrast breaks on
  custom themes.

## Verify

```bash
bin/rails tailwindcss:build 2>/dev/null || bin/rails assets:precompile
grep -rqE "data-theme|--color-primary|\.btn-primary" app/assets/builds public/assets 2>/dev/null \
  && echo "✓ daisyUI theme tokens compiled"
# Render: a btn-primary and a card on bg-base-100; flip data-theme on <html> and confirm
# the whole tree re-skins (light ↔ dark) without per-element changes.
```
