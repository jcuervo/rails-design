# Focus management with Turbo (Drive / Frames / Streams)

Hotwire breaks the browser's normal focus and announcement contract: Turbo Drive swaps
`<body>` without a full navigation, Frames/Streams replace DOM fragments out from under
the user, and none of it announces itself to a screen reader by default. This is the
**most common a11y regression in Rails/Hotwire apps** — and the part automated tools
miss. (Turbo/Stimulus plumbing itself is `../../rails-hotwire/`; here we cover the a11y
contract.)

## Quick Pattern

A persistent live region for Turbo Stream updates, plus focus restoration after a swap:

```erb
<%# app/views/layouts/application.html.erb — render ONCE, empty, near the top of <body> %>
<div id="a11y-status" role="status" aria-live="polite" class="sr-only"></div>
```
```erb
<%# a Turbo Stream can update it so SR users hear the change %>
<%= turbo_stream.update "a11y-status" do %>Post saved.<% end %>
```
```js
// app/javascript/controllers/focus_controller.js — move focus to a swapped frame
import { Controller } from "@hotwired/stimulus"
export default class extends Controller {
  connect() { this.element.setAttribute("tabindex", "-1"); this.element.focus() }
}
```

## When to pick / not pick

- **Always** add a single shared live region for Turbo Stream status messages — it's the
  only way SR users learn that "Saved" / "3 new items" happened.
- **Manage focus** after any swap that removes the user's focused element (inline edit,
  closing a modal, replacing a list) — restore it to a sensible place.
- **Don't over-focus.** Not every stream update should steal focus; reserve focus moves
  for user-initiated actions. Background broadcasts → announce via live region, don't move
  focus.

## Deep Dive

- **Turbo Drive visits.** Turbo updates `<title>` and resets focus to the top on full
  navigations, but in-page Frame visits don't. Turbo dispatches events
  (`turbo:load`, `turbo:frame-load`, `turbo:before-stream-render`) — hook focus logic
  there or via a Stimulus `connect()` on the new content.
- **Focus is lost when its element is removed.** If a Stream replaces the element that had
  focus, focus falls back to `<body>` and keyboard users lose their place. Before/after
  the swap, capture and restore: move focus to the replacement container (give it
  `tabindex="-1"` so it's programmatically focusable but not in the tab order).
- **Inline editing.** Entering edit mode → focus the first input. Saving/cancelling →
  return focus to the control that opened the editor (e.g. the "Edit" button). See
  [../../design-interactions/references/inline-editing.md](../../design-interactions/references/inline-editing.md).
- **Modals.** On open, move focus into the dialog (first focusable / the dialog itself);
  trap focus while open; on close, **return focus to the trigger**. Native `<dialog>`
  + `showModal()` handles trap + Esc; you still restore focus to the opener on close.
- **`aria-busy`.** Turbo sets `aria-busy="true"` on frames during a request — you can
  style/announce loading from it ([../../design-interactions/references/loading-skeleton-states.md](../../design-interactions/references/loading-skeleton-states.md)).
- **Live region politeness.** `polite` waits for a pause (most updates); `assertive`
  interrupts (errors only). The region must be present and empty at first render — adding
  the region and its text together is not announced.
- **Morphing (Turbo 8 page refresh).** Morphing preserves focus and scroll far better than
  replacement — prefer it for "refresh the whole page" broadcasts so you don't have to
  re-manage focus.

## Common Pitfalls

- **No live region** → silent updates; SR users never know the action succeeded.
- **Creating the live region in the same stream that fills it** → nothing announced.
  Keep a persistent empty region in the layout.
- **Modal closes, focus drops to `<body>`** → keyboard user is dumped at the page top.
  Restore focus to the trigger.
- **Auto-focusing on every broadcast** (e.g. another user's update) → focus yanked away
  mid-task. Only move focus for the current user's own actions.
- **Frame swap leaves `aria-expanded`/labels stale** because only part of the widget
  re-rendered — re-render the whole widget or update state in the same action.

## Verify

```bash
# System test (Capybara) — assert focus lands where expected after a Turbo action:
#   click_on "Edit"; assert_equal page.find("#title_input"), page.driver.browser.switch_to.active_element
#   (or assert the editor input is :focus via evaluate_script("document.activeElement.id"))
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
# Manual: keyboard-only — trigger an inline edit / modal / stream update and confirm
# focus moves sensibly and returns on close; with a screen reader, confirm status is announced.
```
