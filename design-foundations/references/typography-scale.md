# Typography & spacing scale

Visual rhythm comes from a **consistent scale** — a small set of type sizes and a
spacing step that everything snaps to. Tailwind ships a well-tuned modular scale; keep
it unless a brand demands a specific ratio. A custom scale is real ongoing maintenance.

## Quick Pattern

**Use the default scale (Recommended).** Just apply the built-in steps:

```erb
<h1 class="text-4xl font-bold tracking-tight">Page title</h1>
<h2 class="text-2xl font-semibold">Section</h2>
<p  class="text-base leading-relaxed text-zinc-700 dark:text-zinc-300">Body copy…</p>
<div class="space-y-4 p-6">…</div>   <%# spacing snaps to the 0.25rem step scale %>
```

**Custom modular scale (when needed).** Define type tokens (v4 `@theme`):

```css
@theme {
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
  --text-step--1: 0.833rem;   /* → text-step--1 */
  --text-step-0:  1rem;
  --text-step-1:  1.2rem;
  --text-step-2:  1.44rem;    /* 1.2 ratio (minor third) */
  --text-step-3:  1.728rem;
}
```

In v3 the same goes under `theme.extend.fontSize`.

## When to pick / not pick

- **Default scale** — almost always. It's been tuned across countless UIs; nothing to
  maintain, and it pairs with the default spacing scale for vertical rhythm.
- **Custom scale** — when a brand system specifies a ratio/sizes, or you need
  **fluid type** (`clamp()`) for large editorial layouts. Own it deliberately.
- **Not** a place for one-off sizes (`text-[13px]`) sprinkled in views — that's how
  scales rot. Add a token if a size recurs; otherwise reconsider it.

## Deep Dive

- **Modular scale = one ratio.** Pick a ratio (1.2 minor third, 1.25 major third,
  1.333 perfect fourth) and derive each step from the last. Bigger ratios = more drama,
  fewer usable steps.
- **Spacing rhythm.** Tailwind's spacing scale is a single multiplier (v4 `--spacing`,
  default `0.25rem`); `p-4` = `1rem`. Keep padding/margins/gaps on the scale so blocks
  align to a grid. Vertical rhythm: prefer `space-y-*`/`gap-*` over ad-hoc margins.
- **Line length & leading.** Aim for **45–75 characters** per line (`max-w-prose` ≈ 65ch)
  and looser leading for body (`leading-relaxed`), tighter for headings
  (`leading-tight`, `tracking-tight`). This is readability, not decoration.
- **Fluid type** with `clamp(min, preferred-vw, max)` scales headings between breakpoints
  without media queries — define as a token: `--text-hero: clamp(2rem, 5vw, 4rem)`.
- **Font loading.** Self-host with `font-display: swap` (or `optional`) to avoid invisible
  text; preload the primary weight. System font stacks (`system-ui`) cost zero bytes and
  are a legitimate default.
- **Weights & numerals.** Limit to 2–3 weights. Use `tabular-nums` (`font-variant-numeric`)
  for tables/figures so digits align.

## Common Pitfalls

- **Too many sizes** → no hierarchy. A handful of steps used consistently reads clearer
  than a dozen.
- **Arbitrary values everywhere** (`text-[17px] mt-[13px]`) → the scale is decorative,
  not enforced. Snap to tokens.
- **Long measure** — full-width body text (>90ch) tanks readability. Constrain with
  `max-w-prose`.
- **Heading leading too loose** → headings float apart from their content. Tighten
  leading and tracking on large sizes.
- **FOIT** (flash of invisible text) from a blocking webfont → set `font-display: swap`.

## Verify

```bash
bin/rails tailwindcss:build 2>/dev/null || bin/rails assets:precompile
# If you added custom type tokens, confirm the utility compiled:
grep -rqE "text-step-|--text-step|--text-hero" app/assets/builds public/assets 2>/dev/null \
  && echo "✓ custom type scale compiled"
# Render a page with h1/h2/body and confirm clear size hierarchy, ~45–75ch measure,
# and consistent vertical spacing (no off-grid margins).
```
