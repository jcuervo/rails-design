# Tokens — plain CSS custom properties

When the app has **no Tailwind** (vanilla CSS, Sprockets/Propshaft asset pipeline,
Bootstrap, or a `cssbundling` setup without a utility framework), hold design tokens
as **CSS custom properties** on `:root`. Framework-free, total control, and the same
mental model — semantic aliases over primitives — just without generated utilities.

## Quick Pattern

```css
/* app/assets/stylesheets/application.css (Propshaft) */
:root {
  /* primitives */
  --blue-500: #3b6df6;
  --zinc-50:  #fafafa;
  --zinc-900: #18181b;

  /* semantic aliases */
  --color-brand:        var(--blue-500);
  --color-surface:      var(--zinc-50);
  --color-text:         var(--zinc-900);

  /* scale */
  --space-4: 1rem;
  --radius-card: 0.75rem;
  --font-sans: "Inter", system-ui, sans-serif;
}

.btn-brand {
  background: var(--color-brand);
  color: #fff;
  padding: var(--space-4);
  border-radius: var(--radius-card);
}
```

## When to pick / not pick

- **Pick** when there's no Tailwind and you don't want to introduce it — most existing
  Bootstrap/legacy apps, or teams that prefer authored CSS.
- **Pick** for runtime-dynamic values you set from JS (`element.style.setProperty`) —
  custom properties cascade and update live.
- **Not** if Tailwind is present → use its theme tokens ([tokens-tailwind-config.md](tokens-tailwind-config.md));
  custom properties there are for one-offs, not the token system.
- **Not** as a reason to avoid the rest of this suite — components/layout/forms skills
  still apply; they just reference your CSS classes instead of utilities.

## Deep Dive

- **Two-tier tokens.** Keep raw *primitives* (`--blue-500`) separate from *semantic*
  tokens (`--color-brand`). Components reference semantic tokens; rebranding swaps one
  alias, not every rule.
- **Theming = redefining the aliases** under a selector: `:root` holds light, and
  `[data-theme="dark"]` (or `.dark`) re-points the semantic tokens to dark primitives.
  See [dark-mode.md](dark-mode.md).
- **Cascade & scope.** Custom properties inherit, so a token set on a subtree overrides
  it locally — good for themed sections without extra classes.
- **`@property` for typed tokens.** Registering a property (`@property --color-brand {
  syntax: "<color>"; inherits: true; initial-value: #3b6df6; }`) enables animation and
  guards against invalid values where supported.
- **Propshaft note.** Propshaft doesn't transform CSS — no Sass needed for custom
  properties, they're native. Keep tokens in one `tokens.css` and import it first.

## Common Pitfalls

- **Inlining literals in components** instead of referencing tokens → no theming reach,
  duplicated values drift.
- **One flat tier** (semantic == primitive) → rebrand touches every rule. Keep the alias
  layer.
- **Fallback-less `var()`** when a token might be undefined → property resolves to its
  initial value (often `unset`); add a fallback: `var(--color-brand, #3b6df6)`.
- **Typos fail silently** — an unknown custom property just doesn't apply; there's no
  build error. Verify in the rendered page.

## Verify

```bash
bin/rails assets:precompile 2>/dev/null
grep -rqE "--color-brand|var\(--color-brand" app/assets public/assets 2>/dev/null \
  && echo "✓ custom-property tokens present"
# Render a swatch using .btn-brand and confirm the color resolves; then flip
# [data-theme="dark"] on <html> and confirm the semantic tokens re-point.
```
