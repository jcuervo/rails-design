# Design tokens — Tailwind theme (`@theme` v4 / config v3)

Tokens are the single source of truth for color, spacing, type, radius, and shadow.
In Tailwind, defining a token also generates its utility classes — so `--color-brand-500`
gives you `bg-brand-500`, `text-brand-500`, `border-brand-500`, etc. **Detect the
Tailwind major first** ([SKILL.md](../SKILL.md) Detect step): v4 defines tokens in CSS,
v3 in JS.

## Quick Pattern

**Tailwind v4 (CSS-first — `tailwindcss-rails ~> 4`).** Tokens live in the CSS
entrypoint under `@theme`:

```css
/* app/assets/tailwind/application.css */
@import "tailwindcss";

@theme {
  /* Color tokens generate bg-/text-/border- utilities automatically */
  --color-brand-50:  oklch(0.97 0.02 256);
  --color-brand-500: oklch(0.62 0.19 256);
  --color-brand-700: oklch(0.48 0.17 256);

  /* Typography & radius tokens */
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
  --radius-card: 0.75rem;     /* → rounded-card */
}
```

**Tailwind v3 (JS config).** Tokens live in `tailwind.config.js`:

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: { brand: { 50: "#eef4ff", 500: "#3b6df6", 700: "#2347b8" } },
      fontFamily: { sans: ["Inter", "ui-sans-serif", "system-ui"] },
      borderRadius: { card: "0.75rem" },
    },
  },
};
```

Then use the generated utilities in any view: `<button class="bg-brand-500 text-white rounded-card">`.

## When to pick / not pick

- **Pick** Tailwind theme tokens whenever Tailwind is in the stack — it's the native,
  tree-shaken, zero-extra-runtime way to hold tokens, and every `design-*` skill
  assumes it.
- **Not** if you're on daisyUI and just want its palette → use its semantic themes
  ([theming-daisyui.md](theming-daisyui.md)); layer brand tokens on top only as needed.
- **Not** if there's no Tailwind → use CSS custom properties ([css-variables.md](css-variables.md)).

## Deep Dive

- **v4 `@theme` vs plain `:root`.** Variables in `@theme` generate utilities *and* are
  exposed as CSS variables; variables in `:root` are just CSS variables (no utilities).
  Put design tokens in `@theme`; put one-off runtime values in `:root`.
- **Namespaces matter in v4.** The prefix decides what gets generated: `--color-*` →
  color utilities, `--font-*` → `font-*`, `--spacing-*`/`--spacing` → spacing scale,
  `--radius-*` → `rounded-*`, `--shadow-*` → `shadow-*`, `--breakpoint-*` → responsive
  variants. Use the right namespace or no utility is emitted.
- **`oklch()` for color** gives perceptually uniform lightness — ramps and contrast are
  easier to reason about than hex/HSL. Tailwind v4's default palette is already oklch.
- **Override vs extend.** v3 `theme.extend` *adds* to defaults; bare `theme.colors`
  *replaces* them. v4 tokens always extend the default theme unless you reset a
  namespace with `--color-*: initial;`. Prefer extending — replacing strands existing
  utilities your UI kit may rely on.
- **Reference tokens from tokens.** Build semantic aliases on primitives:
  `--color-surface: var(--color-zinc-50);` keeps component code semantic
  (`bg-surface`) while the primitive stays swappable.
- **Spacing scale** drives padding/margin/gap/width. In v4 a single `--spacing: 0.25rem`
  multiplier defines the whole numeric scale (`p-4` = `1rem`); override individual steps
  with `--spacing-*` tokens only when you must.

## Common Pitfalls

- **Editing `tailwind.config.js` on a v4 app** that has none → nothing happens; v4
  reads `@theme`. (And vice-versa.) Always detect first.
- **Wrong namespace** (`--brand-500` instead of `--color-brand-500`) → no `bg-brand-500`
  utility is generated, and the class silently does nothing.
- **Replacing instead of extending** the palette → utilities used by daisyUI/Flowbite
  vanish, breaking components.
- **Hardcoding hex in views** (`bg-[#3b6df6]`) instead of a token → theming and dark
  mode can't reach it; it won't change when the brand does.
- **Forgetting to rebuild** — token edits don't show until `tailwindcss:build` /
  `assets:precompile` runs (watch is on in `bin/dev`).

## Verify

```bash
# Build, then confirm the token generated its utility in the compiled CSS:
bin/rails tailwindcss:build 2>/dev/null || bin/rails assets:precompile
grep -rqE "\.bg-brand-500|\.text-brand-500|--color-brand-500" app/assets/builds public/assets 2>/dev/null \
  && echo "✓ brand token + utility compiled"
# Render a swatch and eyeball it:
#   <div class="bg-brand-500 text-white p-4 rounded-card">brand-500</div>
```
