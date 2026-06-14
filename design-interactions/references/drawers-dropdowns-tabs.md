# Drawers, dropdowns & tabs

Three disclosure-family patterns that share one a11y spine: a trigger that owns the
expanded state (`aria-expanded`/`aria-controls`) and a panel that shows/hides. Use the
**UI kit's** versions (daisyUI/Flowbite) when you're already on the kit, or a small
Stimulus `toggle`/`disclosure` controller when you're not. Whichever you pick, the
keyboard contract (arrows, Esc, Home/End, focus order) is owned by
[../../design-accessibility/references/keyboard-navigation.md](../../design-accessibility/references/keyboard-navigation.md)
— meet it; don't re-derive it.

## Quick Pattern

### Off-canvas drawer / sheet (Stimulus toggle)

```erb
<%# trigger owns the state; panel is hidden until shown %>
<button type="button" data-controller="toggle" data-action="toggle#open"
        aria-expanded="false" aria-controls="nav-drawer">Menu</button>

<aside id="nav-drawer" data-toggle-target="panel" hidden
       class="fixed inset-y-0 left-0 w-72 -translate-x-full transition-transform
              data-[open]:translate-x-0 bg-surface shadow-xl">
  <button type="button" data-action="toggle#close" aria-label="Close menu">×</button>
  <%# drawer CONTENTS (nav links) are placement/IA — ../../design-layout-navigation/SKILL.md %>
</aside>
```

```js
// app/javascript/controllers/toggle_controller.js — reuse for drawer & dropdown
import { Controller } from "@hotwired/stimulus"
export default class extends Controller {
  static targets = ["panel"]
  open()  { this.#set(true) }
  close() { this.#set(false) }
  toggle(){ this.#set(this.panelTarget.hidden) }
  // close on Esc / outside click
  connect() { this._esc = (e) => { if (e.key === "Escape") this.close() }; document.addEventListener("keydown", this._esc) }
  disconnect() { document.removeEventListener("keydown", this._esc) }
  #set(open) {
    this.panelTarget.hidden = !open
    this.panelTarget.toggleAttribute("data-open", open)
    this.element.querySelector("[aria-expanded]")?.setAttribute("aria-expanded", String(open))
  }
}
```

### Dropdown menu

Same `toggle` controller; the trigger is a `<button aria-expanded aria-controls>` and the
panel is the menu. The native-first option for a simple show/hide is `<details>/<summary>`
(zero JS, see [../../design-accessibility/references/aria-patterns.md](../../design-accessibility/references/aria-patterns.md)).

### Tabs

```erb
<div data-controller="tabs">
  <div role="tablist" aria-label="Account">
    <button role="tab" id="t-profile" aria-controls="p-profile" aria-selected="true"
            data-action="tabs#select" data-tabs-target="tab">Profile</button>
    <button role="tab" id="t-billing" aria-controls="p-billing" aria-selected="false"
            tabindex="-1" data-action="tabs#select" data-tabs-target="tab">Billing</button>
  </div>
  <div role="tabpanel" id="p-profile" aria-labelledby="t-profile" data-tabs-target="panel">…</div>
  <div role="tabpanel" id="p-billing" aria-labelledby="t-billing" data-tabs-target="panel" hidden>…</div>
</div>
```

The `tabs` controller toggles `aria-selected`, `hidden`, and roving `tabindex`, and moves
selection with arrow keys — that arrow/Home/End behavior is the
[keyboard-navigation.md](../../design-accessibility/references/keyboard-navigation.md)
contract.

## When to pick / not pick

- **UI kit (daisyUI/Flowbite)** — when the kit is already installed; use its
  drawer/dropdown/tabs markup and JS so you match the rest of the app. **Verify its a11y**
  against [../../design-accessibility/SKILL.md](../../design-accessibility/SKILL.md):
  daisyUI's checkbox-driven drawer/dropdown are CSS-only and may not set
  `aria-expanded`/manage focus; Flowbite ships JS that does more. *daisyUI and Flowbite
  APIs and class names drift across majors — confirm against your installed version's docs.*
- **Stimulus `toggle`/`disclosure` controller** — when you're hand-rolling or the kit's
  version doesn't meet the keyboard/focus contract. One small controller covers drawer and
  dropdown; tabs need their own (roving tabindex + arrows).
- **Native `<details>/<summary>`** — simplest disclosure, no JS, correct semantics. Reach
  for it for "show more"/simple menus before writing a controller.

## Deep Dive

- **Disclosure spine.** Trigger is a real `<button>` with `aria-expanded` (toggled in the
  same action that shows/hides) and `aria-controls` → the panel's `id`. This is identical
  for drawers and dropdowns; only the panel's positioning differs.
- **Drawer ≠ navigation IA.** This skill owns the drawer's **open/close behavior**; where
  the nav links live and how the responsive nav collapses is
  [../../design-layout-navigation/SKILL.md](../../design-layout-navigation/SKILL.md).
- **Modal vs non-modal drawer.** A full-screen overlay drawer that traps focus is
  effectively a modal — consider rendering it in a `<dialog>` (see
  [modals-dialogs.md](modals-dialogs.md)) to inherit the trap/Esc/inert for free. A
  side panel that doesn't block the page is non-modal — don't trap focus there.
- **Dropdown keyboard.** A menu of actions should support Arrow Down/Up between items,
  Esc to close (and return focus to the trigger), and close on outside click. A simple
  link-list dropdown can lean on `<details>` and Tab order instead.
- **Tabs keyboard.** `role="tablist"` uses **roving tabindex**: exactly one tab is in the
  tab order (`tabindex="0"`), arrows move selection, Home/End jump to first/last. Don't put
  every tab in the tab order. Full rules:
  [keyboard-navigation.md](../../design-accessibility/references/keyboard-navigation.md).
- **Tabs vs links.** If each "tab" is really a distinct URL/page, use nav links, not the
  tab pattern — the tab role implies same-page panels.
- **Animate with transform.** Slide drawers with `translate-x` + `transition-transform`
  (toggle a `data-open` attribute) rather than mounting/unmounting, so they animate and
  don't thrash layout. Tailwind v4 variants like `data-[open]:translate-x-0` make this
  declarative.

## Common Pitfalls

- **`aria-expanded` never updates** → SR users don't know the panel opened. Toggle it in
  the same action that flips `hidden`.
- **CSS-only kit drawer/dropdown with no `aria-expanded`/focus management** → looks fine,
  fails keyboard/SR. Audit the kit's component, add the missing ARIA or wrap with the
  Stimulus controller.
- **All tabs focusable (`tabindex="0"`)** → breaks the roving-tabindex pattern and the
  arrow-key model. One tab in the tab order at a time.
- **Dropdown/drawer can't be closed by keyboard** → wire Esc and return focus to the
  trigger; don't rely on outside-click alone.
- **Overlay drawer doesn't trap focus / leaves the page reachable behind it** → either
  trap (treat it as a modal/`<dialog>`) or make it genuinely non-modal; don't ship a
  half-modal.
- **`<div onclick>` triggers** → not keyboard operable. Use `<button>`.

## Verify

```bash
bin/rails server -d && sleep 3
curl -fsS localhost:3000/ -o /tmp/p.html
grep -qE 'aria-expanded|aria-controls' /tmp/p.html && echo "✓ disclosure state wired"
grep -qE 'role="tablist"|role="tab"|role="tabpanel"' /tmp/p.html && echo "✓ tabs roles present (if on page)"
grep -qE 'data-controller="(toggle|tabs)"|class="drawer|class="dropdown' /tmp/p.html && echo "✓ drawer/dropdown/tabs mechanism present"
kill "$(cat tmp/pids/server.pid)"
# System test (Turbo needs a JS driver — ../../rails-testing/SKILL.md):
#   click_on "Menu"; assert_selector "#nav-drawer:not([hidden])"
#   assert_selector "[aria-expanded='true']"
#   find("body").send_keys(:escape); assert_selector "#nav-drawer[hidden]"
#   # tabs: arrow-key selection moves aria-selected and reveals the right panel
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
# Then run the keyboard audit: ../../design-accessibility/references/keyboard-navigation.md
```
