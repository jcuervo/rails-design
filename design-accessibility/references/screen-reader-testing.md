# Screen-reader testing

Automation can't tell you whether a control's *name makes sense*, whether the reading
order is coherent, or whether a Turbo update was *announced*. A few minutes with a real
screen reader on each key flow catches what axe never will. You don't need to be an
expert — you need to listen to your own UI.

## Quick Pattern (have a screen reader running in 30 seconds)

- **macOS — VoiceOver:** ⌘+F5 (or triple-press Touch ID). Navigate: `Ctrl+Option+→`
  next item, `Ctrl+Option+U` rotor (lists headings/links/landmarks/form controls).
- **Windows — NVDA:** free download. `NVDA(Insert)+↓` read all; `H` next heading; `D`
  next landmark; `F` next form field; `Tab` between controls.
- **Test in a real browser** (Safari+VoiceOver, Firefox/Chrome+NVDA) — driver behavior
  differs from headless.

Listen for: does every control announce a **name + role + state**? Is the **order**
sensible? When something changes (save, error, results), is it **announced**?

## When to pick / not pick

- **Manual SR testing is required** for key flows (auth, primary task, checkout, forms) —
  there is no automated substitute for "does this make sense to listen to."
- **Spot-check** new custom widgets and any Turbo Stream/Frame interaction.
- **Don't** rely on the SR pass alone — pair with axe (structural) and keyboard
  ([keyboard-navigation.md](keyboard-navigation.md)).

## Deep Dive — what to listen for

- **Names.** Every interactive element announces a meaningful name. Icon buttons say
  "Close button", not "button" (fix with `aria-label`, see [aria-patterns.md](aria-patterns.md)).
  Links say where they go ("Edit profile", not "click here").
- **Headings & landmarks.** The rotor/elements list should show a logical heading outline
  (one h1, ordered levels) and named landmarks (`<nav>`, `<main>`, `<header>`, `<footer>`).
  This is how SR users skim — a flat or jumbled outline makes the page unnavigable.
- **Forms.** Each field announces its label, whether it's required, its current value, and
  on error the message tied to it (`aria-describedby`). Detail:
  [../../design-forms/references/form-accessibility.md](../../design-forms/references/form-accessibility.md).
- **Live updates.** After a Turbo Stream action, a polite live region should speak the
  result ("Saved", "3 results loaded") without yanking focus; errors use `role="alert"`.
  Setup: [focus-management-hotwire.md](focus-management-hotwire.md).
- **Images.** Informative images read their `alt`; decorative ones are silent (`alt=""`).
- **Tables.** Data tables announce row/column headers as you move between cells (`<th
  scope>`); layout-only tables shouldn't be tables.
- **Dynamic state.** Expanding a menu announces "expanded"; checking a box announces
  "checked" — i.e. ARIA state is wired and updates.

## Common Pitfalls

- **"Button. Button. Button."** — icon controls with no names. Add `aria-label`.
- **"Link, link, link"** for "Read more" repeated — names aren't unique/descriptive.
- **Silent Turbo updates** — no live region, so SR users don't know anything happened.
- **Focus dumped to page top** after a modal/stream swap — disorienting; manage focus.
- **Reading order ≠ visual order** because layout was done with CSS order/positioning — SR
  follows the DOM. Fix source order.
- **Whole page is one big "clickable"** (div soup) — no landmarks/headings to navigate by.

## Verify

```bash
# This step is inherently manual — schedule it for each key flow:
#  1) Turn on VoiceOver (⌘F5) or NVDA. Close your eyes or look away.
#  2) Tab through the flow: every control has a clear name + role + state.
#  3) Open the rotor/elements list: headings outline is logical, landmarks are named.
#  4) Trigger a Turbo save/error/load: it's announced (polite for status, assertive for error).
# Pair with the automated structural pass:
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system   # axe: names, roles, labels present
```
