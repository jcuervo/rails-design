# Keyboard navigation

Every interactive thing must work with the keyboard alone — that's WCAG 2.1.1, and it's
the fastest way to find a11y bugs: unplug the mouse and try to use the page. If you
can't reach it, focus it, or operate it with the keyboard, neither can a large group of
users.

## Quick Pattern

A skip link + focus-visible styling — the two things every app needs:

```erb
<%# first focusable element in <body> — jumps past the nav %>
<a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:p-3 focus:bg-base-100">
  Skip to content
</a>
<header>…</header>
<main id="main" tabindex="-1">…</main>
```
```css
/* Always-visible focus — restyle, never remove. :focus-visible = keyboard only */
:where(a, button, input, select, textarea, [tabindex]):focus-visible {
  outline: 2px solid var(--color-brand);
  outline-offset: 2px;
}
```

## When to pick / not pick

- **Native elements first** — `<button>`, `<a href>`, `<input>`, `<select>` are keyboard
  operable for free. This is the whole game: use them and most of keyboard access is done.
- **Custom widgets** (menus, tabs, comboboxes) need explicit key handling — match the
  expected keys below; don't invent your own.
- **Never** use positive `tabindex` (`tabindex="1"`) to reorder focus — fix DOM order
  instead.

## Deep Dive — expected keys per widget

| Widget | Keys |
|---|---|
| Button | Enter **and** Space activate |
| Link | Enter activates |
| Checkbox/toggle | Space toggles |
| Radio group | Arrows move + select within the group; Tab enters/leaves the group |
| Select / listbox | Arrows move, Enter/Space select, Esc closes |
| Menu (disclosure) | Enter/Space/Down opens, arrows move, Esc closes + returns focus |
| Tabs | Arrows switch tabs, Tab moves into the panel |
| Dialog/modal | Esc closes; focus trapped inside while open |
| Combobox | Type filters, arrows move, Enter selects, Esc closes |

- **`tabindex` values:** `0` = in natural tab order; `-1` = focusable only via script
  (use for swap targets, modal containers, `<main id>` skip target); positive = banned.
- **Focus order = DOM order.** Keep source order matching visual/reading order; use CSS
  (fl/grid `order` sparingly) rather than tabindex to rearrange. Mismatches confuse
  keyboard and SR users.
- **Focus trap (modals only).** While a modal is open, Tab cycles within it and can't
  reach the page behind (use native `<dialog>` `showModal()` which inerts the background,
  or `inert` on the rest). Everything *else* must **never** trap focus (2.1.2).
- **Skip links & landmarks.** A "skip to content" link plus `<nav>/<main>/<header>/
  <footer>` lets keyboard and SR users jump blocks (2.4.1).
- **Roving tabindex** for composite widgets (toolbars, tablists): one item is `tabindex="0"`,
  the rest `-1`, arrows move the `0`. Keeps Tab stops to one per widget.
- **Target size (2.5.8).** Keyboard-reachable isn't enough — pointer targets ≥ 24×24px.
- **Focus not obscured (2.4.11, new in 2.2).** Sticky headers/footers must not cover the
  focused element — add `scroll-margin-top` to account for the sticky bar.

## Common Pitfalls

- **`outline: none`** (or Tailwind `outline-none`) without a visible replacement → invisible
  keyboard focus. Use `:focus-visible` styles.
- **`<div onclick>`** → unreachable by keyboard. Use `<button>`.
- **Custom dropdown** that opens on click but ignores arrows/Esc → unusable by keyboard.
- **Positive `tabindex`** → unpredictable order that breaks as the page grows.
- **Focus trap outside a modal** (e.g. a sticky widget grabbing focus) → user can't leave.
- **Hidden-but-focusable** content (`display:none` is fine; `visibility:hidden` off-screen
  links that are still tabbable) → phantom tab stops. Use `hidden`/`inert`/`sr-only` correctly.

## Verify

```bash
# Manual is primary here — automation can't judge focus order or key handling:
#  1) Unplug/ignore the mouse. Tab from the top: can you reach EVERY control?
#  2) Is focus ALWAYS visible? Is the order logical?
#  3) Operate each widget with its expected keys (table above). Esc closes overlays.
#  4) Modal: Tab stays inside; Esc closes and returns focus to the opener.
# Automated guardrails axe can assert:
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system   # no positive tabindex, names present
```
