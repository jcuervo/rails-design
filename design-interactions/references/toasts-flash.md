# Toasts & flash notifications

Transient feedback — "Saved", "3 items imported", "Couldn't connect" — rendered from
Rails `flash` into a **persistent live region** so screen readers announce it, with a
Stimulus controller for auto-dismiss + transition, and a `turbo_stream` path to push
toasts after actions or background broadcasts. The simplest version is a static,
server-rendered flash with no JS at all. The live-region rules are owned by
[../../design-accessibility/references/focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md)
— this file is the visual/UX shape on top.

## Quick Pattern (Stimulus auto-dismiss + Turbo Stream — Recommended)

A **persistent, empty** live-region container lives in the layout; toasts are appended
into it (so the region exists before its content changes — the announcement rule).

```erb
<%# app/views/layouts/application.html.erb — render ONCE, near top of <body>, empty %>
<div id="toasts" role="status" aria-live="polite"
     class="fixed top-4 right-4 z-50 flex flex-col gap-2"></div>
<%= render "layouts/flash" %>  <%# seeds toasts from any flash set on a full page load %>
```

```erb
<%# app/views/layouts/_flash.html.erb — on a full page load, render each flash as a toast
    directly into the region's initial markup (the region is appended-to thereafter) %>
<% flash.each do |type, message| %>
  <%= turbo_stream.append "toasts" do %>
    <%= render "shared/toast", type: type, message: message %>
  <% end %>
<% end %>
```

```erb
<%# app/views/shared/_toast.html.erb — one toast; auto-dismisses itself %>
<div data-controller="toast" data-toast-delay-value="4000"
     role="<%= type.to_s == 'alert' ? 'alert' : 'status' %>"
     class="rounded-md px-4 py-3 shadow transition data-[leaving]:opacity-0
            <%= type.to_s == 'alert' ? 'bg-red-600 text-white' : 'bg-zinc-900 text-white' %>">
  <%= message %>
  <button type="button" data-action="toast#dismiss" aria-label="Dismiss">×</button>
</div>
```

```js
// app/javascript/controllers/toast_controller.js
import { Controller } from "@hotwired/stimulus"
export default class extends Controller {
  static values = { delay: { type: Number, default: 4000 } }
  connect() { if (this.delayValue) this.timer = setTimeout(() => this.dismiss(), this.delayValue) }
  disconnect() { clearTimeout(this.timer) }
  dismiss() {
    this.element.setAttribute("data-leaving", "")
    this.element.addEventListener("transitionend", () => this.element.remove(), { once: true })
  }
}
```

**Push a toast after a controller action or a broadcast** with a Turbo Stream that appends
into the same region (the Turbo Stream/broadcast plumbing is `../../rails-hotwire/SKILL.md`):

```erb
<%# create.turbo_stream.erb %>
<%= turbo_stream.append "toasts" do %>
  <%= render "shared/toast", type: :notice, message: "Project created" %>
<% end %>
```

Because errors are urgent, render them into a region with `role="alert"`/
`aria-live="assertive"`; non-urgent status stays `polite`. That politeness distinction is
the [focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md) rule.

## When to pick / not pick

- **Stimulus auto-dismiss + Turbo Stream** — the default. Transient, stackable, and
  pushable from server actions *and* background broadcasts (`Turbo::StreamsChannel`). Use
  when feedback should appear without a full navigation or arrive from another process.
- **Static flash (no JS)** — a server-rendered banner shown on the next page render and
  gone after the following navigation. Use when you don't need transient/stacked toasts,
  want zero JS, and a page reload always follows the action. It does **not** auto-dismiss
  in place and won't appear without a navigation/stream.

## Deep Dive

- **One persistent region, appended into.** The live region must exist **empty** in the
  layout before any message lands; appending a toast into it is what gets announced.
  Creating the region and its text in the same stream announces nothing — the cardinal
  live-region mistake ([focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md)).
- **`status`/`polite` vs `alert`/`assertive`.** Success/info → `role="status"`
  (`aria-live="polite"`), waits for a pause. Errors → `role="alert"`
  (`aria-live="assertive"`), interrupts. Map your flash keys (`notice`→status,
  `alert`→alert) accordingly.
- **Don't move focus to a toast.** A toast announces; it must not steal focus from the
  user's task. (Contrast with modals, which do take focus.) Background broadcasts
  especially: announce, never focus.
- **Auto-dismiss timing.** ~4–6s for short messages; **errors and anything actionable
  should persist** (no auto-dismiss) and offer a manual close. Always provide a dismiss
  button regardless of timer — auto-dismiss is an enhancement, not the only exit.
- **Stacking & limits.** Appending stacks toasts top-down; cap the visible count (drop or
  collapse the oldest) so a burst of broadcasts doesn't bury the screen.
- **Reduced motion.** Gate the enter/leave transition behind
  `motion-safe:`/`prefers-reduced-motion` so dismissal doesn't animate for users who opt
  out; the toast should still remove itself.
- **Flash after a Turbo Stream submit.** When a form responds with a stream (no redirect),
  the flash won't render via the normal layout — push the toast in the same
  `.turbo_stream.erb` response (the `append "toasts"` above).
- **Component reuse.** The toast is a component; build it from
  [../../design-components/SKILL.md](../../design-components/SKILL.md) and pull colors from
  [../../design-foundations/SKILL.md](../../design-foundations/SKILL.md) rather than
  hard-coding a palette.

## Common Pitfalls

- **Live region created with its content in one stream** → silent for SR users. Keep a
  persistent empty region in the layout; append into it.
- **Errors in a `polite` region** → an error might never interrupt and be missed. Route
  errors to `role="alert"`/`assertive`.
- **Auto-dismissing errors** → the user blinks and misses what went wrong. Persist errors;
  require manual dismiss.
- **Toast steals focus** → yanks the user out of their task / re-announces on every
  broadcast. Announce, don't focus.
- **No manual close** → a timer-only toast traps a slow reader. Always include a dismiss
  button.
- **Flash lost on a stream-only submit** → no navigation means the layout flash never
  renders. Append the toast in the stream response.

## Verify

```bash
bin/rails server -d && sleep 3
curl -fsS localhost:3000/ -o /tmp/p.html
grep -qE 'id="toasts"' /tmp/p.html && echo "✓ toast region present"
grep -qE 'aria-live="polite"|role="status"' /tmp/p.html && echo "✓ persistent live region in layout"
# trigger an action that sets flash, follow the stream response, and confirm a toast appends:
#   curl -fsS -X POST localhost:3000/projects -H "Accept: text/vnd.turbo-stream.html" … \
#     | grep -qE 'turbo-stream action="append" target="toasts"' && echo "✓ toast pushed via stream"
kill "$(cat tmp/pids/server.pid)"
# System test (Turbo needs a JS driver — ../../rails-testing/SKILL.md):
#   click_on "Save"; assert_selector "#toasts [role='status']", text: "Saved"
#   # then assert it auto-dismisses (toast disappears after the delay) and that an
#   # error renders into role='alert'. Focus must NOT move to the toast.
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
# Manual: with a screen reader, fire a toast and confirm it's announced without taking focus.
```
