# WCAG 2.2 AA checklist

A practical, Rails/Hotwire-oriented pass over the criteria that actually bite. This is
the **conformance-target deep dive** for the menu — AA is the recommended target; AAA
and A reference the same list at different bars. Not the full spec text; the high-yield
subset plus what WCAG **2.2** added.

## How to use this

Walk a page top to bottom and check each group. Anything you can automate, automate
([axe-system-tests.md](axe-system-tests.md)); the rest are manual keyboard/screen-reader
checks. Fix at the **token/component** level so the fix propagates, not page-by-page.

## Perceivable

- **Text alternatives (1.1.1).** Every `<img>` has `alt`; decorative images use `alt=""`.
  Icon-only buttons get an accessible name (`aria-label`) — see [aria-patterns.md](aria-patterns.md).
- **Info & relationships (1.3.1).** Use real semantic structure: one `<h1>`, ordered
  heading levels, `<ul>/<ol>` for lists, `<table>` with `<th scope>` for data, `<label>`
  bound to every field ([../../design-forms/references/form-accessibility.md](../../design-forms/references/form-accessibility.md)).
- **Meaningful sequence (1.3.2) / Orientation (1.3.4) / Identify input purpose (1.3.5).**
  DOM order matches reading order; don't lock orientation; set `autocomplete` on personal
  fields.
- **Contrast (1.4.3 / 1.4.11).** Text ≥ 4.5:1 (large ≥ 3:1); UI components & graphics
  ≥ 3:1. Full detail in [color-contrast.md](color-contrast.md); set safe tokens in
  `../../design-foundations/references/color-and-contrast.md`.
- **Use of color (1.4.1).** Never color-only meaning — pair with text/icon.
- **Reflow (1.4.10) & resize (1.4.4).** Usable at 320px wide and at 200% zoom with no
  loss of content/function (Tailwind responsive utilities; `../../design-layout-navigation/`).
- **Text spacing (1.4.12)** and **content on hover/focus (1.4.13)** — tooltips/popovers
  must be dismissable, hoverable, and persistent.

## Operable

- **Keyboard (2.1.1) & no trap (2.1.2).** Everything works with the keyboard; focus can
  always leave a component. Full coverage: [keyboard-navigation.md](keyboard-navigation.md).
- **Focus order (2.4.3) & visible focus (2.4.7).** Logical tab order; an always-visible
  focus indicator (never `outline: none` without a replacement).
- **Bypass blocks (2.4.1).** A "skip to content" link and landmark regions (`<nav>`,
  `<main>`, `<header>`, `<footer>`).
- **Page titled (2.4.2) & headings/labels (2.4.6).** Unique, descriptive `<title>` per
  page (Turbo updates it from the response `<title>`); descriptive headings/labels.
- **Target size (2.5.8 — new in 2.2).** Interactive targets ≥ **24×24 CSS px** (or have
  adequate spacing). Affects icon buttons, close "×", pagination links
  (`../../design-layout-navigation/`).
- **Dragging movements (2.5.7 — new in 2.2).** Any drag action has a single-pointer
  (click/tap) alternative.

## Understandable

- **Language of page (3.1.1).** `<html lang="en">` is set.
- **On focus / on input (3.2.1 / 3.2.2).** Focusing or changing a field doesn't trigger
  a surprise context change (no auto-submit on select without warning).
- **Consistent help (3.2.6 — new in 2.2).** Help/contact mechanisms appear in a
  consistent order across pages.
- **Error identification & suggestion (3.3.1 / 3.3.3).** Errors are named in text and tied
  to their field; suggest a fix. Form error UX: [../../design-forms/references/validation-error-ux.md](../../design-forms/references/validation-error-ux.md).
- **Redundant entry (3.3.7 — new in 2.2).** Don't ask for the same info twice in a flow
  (autofill/carry forward) — relevant to multi-step forms.
- **Accessible authentication (3.3.8 — new in 2.2).** No cognitive-function test (e.g.
  transcribing a code) without an alternative; allow paste into OTP fields, support
  password managers.

## Robust

- **Parsing / Name-Role-Value (4.1.2).** Custom widgets expose correct name, role, state
  ([aria-patterns.md](aria-patterns.md)).
- **Status messages (4.1.3).** Status updates (saved, error count, results loaded)
  announce via `role="status"`/`aria-live` without moving focus — critical for Turbo
  Stream updates ([focus-management-hotwire.md](focus-management-hotwire.md)).

## What WCAG 2.2 added (quick list)

2.4.11 Focus not obscured (sticky headers mustn't hide the focused element) · 2.5.7
Dragging alternatives · 2.5.8 Target size 24px · 3.2.6 Consistent help · 3.3.7
Redundant entry · 3.3.8 Accessible authentication. (4.1.1 Parsing was *removed* in 2.2.)

## Common Pitfalls

- **`div`/`span` as buttons** → no role, no keyboard. Use `<button>`.
- **Removing focus outlines** for looks → invisible keyboard focus. Restyle, don't remove.
- **Sticky headers** covering the focused field (2.4.11) → add `scroll-margin-top`.
- **Tiny icon buttons / close "×"** under 24px (2.5.8).
- **Turbo Stream updates** with no live region → screen-reader users never hear "saved"
  or "3 results."

## Verify

```bash
# Automated subset (the ~30–50% axe catches):
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system   # asserts axe clean
# Manual, per key page:
#  - Tab through: logical order, focus always visible, nothing trapped, targets ≥24px
#  - Zoom to 200% and narrow to 320px: content reflows, nothing lost
#  - Screen reader: headings/landmarks navigable, controls named, status announced
```
