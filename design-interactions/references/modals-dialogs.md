# Modals / dialogs

Build modals on the native `<dialog>` element + `showModal()` — it gives you a focus
trap, Esc-to-close, the `::backdrop`, and an inert background **for free**, which is most
of the a11y work. Lazy-load the contents through a Turbo Frame so the dialog markup isn't
shipped until it's opened. A tiny Stimulus `dialog` controller handles open/close and the
backdrop click; reach for a custom `role="dialog"` overlay only when `<dialog>` can't fit.

## Quick Pattern (native `<dialog>` + Turbo Frame + Stimulus — Recommended)

The trigger loads a frame; the frame's response is the `<dialog>`, which the controller
opens on connect. Turbo/Stimulus wiring mechanics are `../../rails-hotwire/SKILL.md`.

```erb
<%# index.html.erb — the trigger lazy-loads the dialog into a frame %>
<%= link_to "New project", new_project_path,
      data: { turbo_frame: "modal" } %>
<%= turbo_frame_tag "modal" %>  <%# empty; filled on click %>
```

```erb
<%# projects/new.html.erb — the frame response IS the dialog %>
<%= turbo_frame_tag "modal" do %>
  <dialog data-controller="dialog" data-action="click->dialog#backdropClose"
          aria-labelledby="modal-title" class="backdrop:bg-black/50 rounded-lg p-0">
    <div class="p-6">
      <h2 id="modal-title" class="text-lg font-semibold">New project</h2>
      <%# form/field UX is ../../design-forms/SKILL.md %>
      <%= render "form", project: @project %>
      <button type="button" data-action="dialog#close" aria-label="Close">×</button>
    </div>
  </dialog>
<% end %>
```

```js
// app/javascript/controllers/dialog_controller.js
import { Controller } from "@hotwired/stimulus"
export default class extends Controller {
  connect() { if (!this.element.open) this.element.showModal() }  // native trap + Esc + inert
  close()   { this.element.close() }
  // close only when the click is on the <dialog> itself (the backdrop), not its contents
  backdropClose(e) { if (e.target === this.element) this.element.close() }
}
```

`showModal()` handles the focus trap, Esc, and background inertness. You still owe one
thing it does **not** do reliably across swaps: **return focus to the trigger on close**.
That focus contract is owned by
[../../design-accessibility/references/focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md)
— follow it; don't reinvent it here.

## When to pick / not pick

- **Native `<dialog>` + Turbo Frame** — the default. Least JS, best built-in a11y, content
  server-rendered and lazy-loaded. Pick this unless you have a concrete reason not to.
- **UI-kit modal (daisyUI/Flowbite)** — when you're already all-in on the kit and want its
  markup/animation; you inherit its open/close JS and behavior. See
  [drawers-dropdowns-tabs.md](drawers-dropdowns-tabs.md).
- **Custom `role="dialog"` overlay** — only when `<dialog>` genuinely can't fit (e.g. you
  must support a context where `<dialog>` is unavailable, or you need a non-modal popover
  layered in a way `<dialog>` won't allow). You then **own** the focus trap, Esc, scroll
  lock, and inert background by hand — significantly more code and more ways to fail a11y.

## Deep Dive

- **Lazy-load, don't pre-render.** Keep the dialog body out of the initial page; an empty
  `turbo_frame_tag "modal"` is filled by the trigger's frame response. The page stays
  light and the form is always fresh (correct CSRF token, latest data).
- **`showModal()` vs `show()`.** `showModal()` is the modal one — it adds the top layer,
  the `::backdrop`, the focus trap, Esc, and makes the rest of the page inert. Plain
  `show()` does none of that; use `showModal()` for modals.
- **Closing routes.** Esc and `form method="dialog"`/`dialog.close()` all fire the
  `close` event. Wire your "cancel"/"×" buttons to `dialog#close`. After a successful
  submit, have the Turbo Stream response `turbo_stream.update "modal", ""` (empty the
  frame) or render a stream that calls close — keep the close path single and explicit.
- **Backdrop click to dismiss** is a convention, not a requirement; when you offer it,
  only close when `e.target === this.element` (the click landed on the `<dialog>` box,
  i.e. the backdrop) so clicks inside the content don't dismiss.
- **Scroll lock.** `showModal()` makes the background inert but does not lock body scroll
  in every browser; if the page scrolls behind the modal, add `overflow: hidden` on
  `<html>` while open (toggle it in `connect`/`disconnect`).
- **Labelling.** Give the dialog an accessible name via `aria-labelledby` pointing at its
  heading (or `aria-label`). Native `<dialog>` already exposes the dialog role — don't add
  `role="dialog"` to it. ARIA specifics:
  [../../design-accessibility/references/aria-patterns.md](../../design-accessibility/references/aria-patterns.md).
- **Custom overlay contract.** If you must hand-roll: `role="dialog" aria-modal="true"`,
  labelled by its title, a manual focus trap (cycle Tab/Shift+Tab within), Esc to close,
  background `inert`/`aria-hidden`, and focus return on close — all per
  [../../design-accessibility/references/focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md).

## Common Pitfalls

- **Using `show()` instead of `showModal()`** → no trap, no backdrop, no inert background;
  you've shipped a non-modal that looks modal and fails keyboard/SR users.
- **Backdrop handler dismisses on inner clicks** → guard with `e.target === this.element`;
  otherwise clicking a field or button inside closes the dialog.
- **Focus not returned to the trigger on close** → keyboard user is dumped at the page top.
  This is the one thing `<dialog>` doesn't fully guarantee across Turbo swaps — handle it.
- **Pre-rendering the modal in the page** → stale form, duplicated CSRF/ids, heavier page.
  Lazy-load via the frame instead.
- **Adding `role="dialog"` to a native `<dialog>`** → redundant role. The element already
  has it.
- **Animating with `display:none`/`hidden`** → breaks the top-layer/`::backdrop` model.
  Animate opacity/transform and let `close()` remove it from the top layer.

## Verify

```bash
bin/rails server -d && sleep 3
curl -fsS localhost:3000/projects -o /tmp/p.html
grep -qE 'turbo-frame id="modal"|data-turbo-frame="modal"' /tmp/p.html && echo "✓ modal frame present"
# fetch the frame response itself and confirm it renders a native <dialog> with a label:
curl -fsS localhost:3000/projects/new -H "Turbo-Frame: modal" -o /tmp/m.html
grep -qE "<dialog" /tmp/m.html && echo "✓ native <dialog> in frame response"
grep -qE "aria-labelledby|aria-label" /tmp/m.html && echo "✓ dialog has an accessible name"
grep -q "data-controller=\"dialog\"" /tmp/m.html && echo "✓ dialog controller wired"
kill "$(cat tmp/pids/server.pid)"
# System test (Turbo needs a JS driver — ../../rails-testing/SKILL.md):
#   click_on "New project"        # frame loads, showModal() runs
#   assert_selector "dialog[open]"
#   find("body").send_keys(:escape); assert_no_selector "dialog[open]"
#   # and assert focus RETURNED to the trigger — see focus-management-hotwire.md
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
```
