# Color & contrast at the token level

The cheapest accessibility win is picking **contrast-safe color tokens once**, at the
source, so every component downstream inherits accessible defaults. This reference is
the *foundations* slice — choosing token pairs that pass WCAG AA. The full per-component
audit, ARIA, and tooling live in `../../design-accessibility/` (canonical); don't
duplicate it here.

## Quick Pattern

Define foreground/background **pairs** as semantic tokens and verify each pair's ratio
before it propagates:

```css
@theme {
  --color-surface:      oklch(1 0 0);        /* white */
  --color-on-surface:   oklch(0.27 0 0);     /* near-zinc-900 — ~12:1 on white ✓ */
  --color-brand:        oklch(0.55 0.17 256);
  --color-on-brand:     oklch(1 0 0);        /* white text on brand — verify ≥ 4.5:1 */
  --color-muted:        oklch(0.45 0.01 256);/* secondary text — must still hit 4.5:1 */
}
```

Components then use the pair (`bg-surface text-on-surface`, `bg-brand text-on-brand`)
and contrast is guaranteed by construction.

## WCAG AA targets (the numbers to design to)

- **Normal text:** ≥ **4.5:1** contrast against its background.
- **Large text** (≥ 24px, or ≥ 18.66px bold): ≥ **3:1**.
- **UI components & graphics** (borders of inputs, icons, focus rings, chart strokes):
  ≥ **3:1** against adjacent colors (WCAG 2.2 SC 1.4.11).
- **Don't rely on color alone** to convey meaning (errors, status) — pair with text or
  an icon (SC 1.4.1).

## When to pick / not pick

- **Always** verify token *pairs*, not single colors — contrast is a relationship.
- Pick **oklch** lightness to reason about ramps: equal lightness steps ≈ equal
  perceived contrast, which makes hitting targets predictable.
- **Not** the place for the full audit — focus state, keyboard, screen readers, and
  axe automation are `../../design-accessibility/`. Set safe tokens here; audit there.

## Deep Dive

- **Muted/secondary text is the usual failure.** "Gray on white" placeholders and helper
  text routinely fall below 4.5:1. Pick the lightest gray that still passes on every
  surface it appears on (light *and* dark).
- **Dark mode needs its own pairs.** A pair that passes on white can fail on
  `zinc-900`. Verify both themes — token-level dark mode ([dark-mode.md](dark-mode.md))
  means each semantic token has a light and dark value; check both.
- **Brand color as a background** rarely passes with dark text — that's why `--color-on-brand`
  is usually white. Don't put `text-brand` on a light surface for body copy if the brand
  is mid-light; it'll miss 4.5:1.
- **Focus rings and borders** are UI components → 3:1 minimum. A `ring-brand` that's too
  pale fails even though the button text passes. (Focus visibility detail:
  `../../design-accessibility/`.)
- **Compute ratios, don't eyeball.** Use a checker (browser devtools contrast, the
  WebAIM ratio, or axe) on the actual token values.

## Common Pitfalls

- **Placeholder text as the label** → low contrast *and* a usability problem; use real
  labels (`../../design-forms/`).
- **Passing in light, failing in dark** (or vice-versa) → always test both palettes.
- **Status by hue only** (red/green) → invisible to many; add an icon/text.
- **Disabled controls** intentionally fall below contrast and are exempt — but make sure
  *enabled* low-emphasis text still passes.

## Verify

```bash
# Programmatic check across rendered pages (axe flags color-contrast violations):
#   add to a system test → page.execute_script(axe-core) and assert no
#   "color-contrast" violations. Full setup: ../../design-accessibility/references/axe-system-tests.md
bin/rails tailwindcss:build 2>/dev/null || bin/rails assets:precompile
echo "Manually: open devtools → inspect body text & muted text → contrast ≥ 4.5:1 (≥3:1 large/UI), in BOTH light and dark."
```

Then route to `../../design-accessibility/SKILL.md` for the full WCAG 2.2 AA audit.
