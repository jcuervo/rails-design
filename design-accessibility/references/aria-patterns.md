# ARIA patterns (and when NOT to use ARIA)

The first rule of ARIA: **don't use ARIA if a native element does the job.** A
`<button>`, `<a href>`, `<nav>`, `<dialog>`, `<details>`, `<label>`, and the
`<input>` family carry role, state, and keyboard behavior for free. ARIA only *describes*
— it never adds behavior. This reference covers the handful of patterns Rails UIs
actually need; the interaction mechanics live in `../../design-interactions/`.

## Quick Pattern

Accessible name for an icon-only control, plus a disclosure (the most common needs):

```erb
<%# icon button — give it a name %>
<button type="button" aria-label="Close" class="btn btn-ghost">
  <svg aria-hidden="true">…</svg>
</button>

<%# disclosure / toggle — native <details> needs no ARIA at all %>
<details>
  <summary>Advanced options</summary>
  <div>…</div>
</details>

<%# if you must build a custom toggle, expose its state %>
<button type="button" aria-expanded="false" aria-controls="panel-1">Menu</button>
<div id="panel-1" hidden>…</div>
```

## When to pick / not pick (native vs ARIA)

| Need | Use native | Reach for ARIA only when |
|---|---|---|
| Click action | `<button>` | never — always `<button>` |
| Navigation | `<a href>` | never |
| Show/hide | `<details>/<summary>` | building a custom disclosure that can't be `<details>` |
| Modal | `<dialog>` | a legacy custom overlay (then `role="dialog" aria-modal="true"`) |
| Label a field | `<label for>` | labeling a non-form widget (`aria-label`/`aria-labelledby`) |

If you're adding `role="button"` to a `<div>`, stop — use `<button>`. **No ARIA is
better than wrong ARIA**, which actively misleads assistive tech.

## Deep Dive — the patterns Rails UIs need

- **Accessible name, in priority order:** `aria-labelledby` → `aria-label` → native
  content/`<label>` → `title`. Icon-only buttons need `aria-label`; the `<svg>` inside
  gets `aria-hidden="true"`.
- **Disclosure (dropdowns, accordions, "show more"):** trigger is a `<button>` with
  `aria-expanded` (true/false) and `aria-controls` pointing at the panel id; toggle the
  panel's `hidden` and the `aria-expanded` value together.
- **Dialog/modal:** prefer native `<dialog>` + `showModal()` (focus trap + Esc + inert
  background are built in). Custom overlay → `role="dialog" aria-modal="true"`, labelled
  by its title (`aria-labelledby`), with manual focus trap. Mechanics:
  [../../design-interactions/references/modals-dialogs.md](../../design-interactions/references/modals-dialogs.md);
  focus on open/close: [focus-management-hotwire.md](focus-management-hotwire.md).
- **Tabs:** `role="tablist"` > `role="tab"` (with `aria-selected`, `aria-controls`) and
  `role="tabpanel"` (with `aria-labelledby`); arrow-key navigation expected
  ([keyboard-navigation.md](keyboard-navigation.md)).
- **Live regions (status):** `role="status"` / `aria-live="polite"` for non-urgent
  ("Saved", "3 results"); `role="alert"` / `aria-live="assertive"` for urgent (errors).
  The region must exist in the DOM *before* its content changes — critical for Turbo
  Streams ([focus-management-hotwire.md](focus-management-hotwire.md)).
- **State vs property:** states change (`aria-expanded`, `aria-checked`,
  `aria-selected`, `aria-disabled`, `aria-busy`) and must update as the UI changes;
  properties are static (`aria-label`, `aria-labelledby`, `aria-controls`).
- **`aria-hidden`** removes an element from the a11y tree — use on decorative
  icons/duplicate content; **never** on a focusable element (creates a "ghost" focus).

## Common Pitfalls

- **`role="button"` on a `<div>`** without adding `tabindex="0"` + Enter/Space handlers →
  not keyboard operable. Just use `<button>`.
- **Stale states** — `aria-expanded` left `false` after opening; toggle it in the same
  action that shows the panel.
- **Live region added at the same time as its content** → not announced. Render the empty
  region first, then update its contents.
- **`aria-label` overriding visible text** with a different string → screen-reader users
  hear something other than what's shown. Keep them consistent.
- **Redundant roles** (`<nav role="navigation">`, `<button role="button">`) → noise; the
  native role is already there.

## Verify

```bash
# axe flags many ARIA misuses (invalid roles, required attrs, hidden focusable):
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
# Manual: with a screen reader, each custom widget announces a correct NAME + ROLE +
# STATE, and state updates as you operate it (expanded/collapsed, selected, checked).
```
