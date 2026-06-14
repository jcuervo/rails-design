# Inline editing (click-to-edit)

Click-to-edit swaps a read-only display of a field or row for an edit form **in place**,
then swaps back on save or cancel — all inside a Turbo Frame, no full navigation. The
visual shape here is the swap and the **focus choreography**: focus the input on enter,
return focus to the trigger on save/cancel. The field UX itself — labels, validation,
error display — belongs to [../../design-forms/SKILL.md](../../design-forms/SKILL.md);
the Turbo Frame mechanics belong to [../../rails-hotwire/SKILL.md](../../rails-hotwire/SKILL.md).

## Quick Pattern (Turbo Frame swap)

Each editable field/row is its own frame, identified per-record. The "Edit" link loads
the edit partial into the frame; submit/cancel swap the display partial back.

```erb
<%# app/views/projects/_name.html.erb — the DISPLAY state %>
<%= turbo_frame_tag dom_id(project, :name) do %>
  <div class="flex items-center gap-2">
    <span><%= project.name %></span>
    <%= link_to "Edit", edit_project_path(project),
          class: "text-sm underline", data: { turbo_frame: dom_id(project, :name) } %>
  </div>
<% end %>
```

```erb
<%# app/views/projects/edit.html.erb — the EDIT state (same frame id) %>
<%= turbo_frame_tag dom_id(@project, :name) do %>
  <%= form_with model: @project, data: { controller: "autofocus" } do |f| %>
    <%# label/error UX is ../../design-forms/SKILL.md %>
    <%= f.label :name, class: "sr-only" %>
    <%= f.text_field :name, data: { autofocus_target: "input" } %>
    <%= f.submit "Save" %>
    <%= link_to "Cancel", project_path(@project),
          data: { turbo_frame: dom_id(@project, :name) } %>
  <% end %>
<% end %>
```

```js
// app/javascript/controllers/autofocus_controller.js — focus the input on enter
import { Controller } from "@hotwired/stimulus"
export default class extends Controller {
  static targets = ["input"]
  connect() {
    const el = this.hasInputTarget ? this.inputTarget : this.element.querySelector("input, textarea, select")
    el?.focus()
    el?.setSelectionRange?.(el.value.length, el.value.length)  // caret at end, don't select-all
  }
}
```

On **save**, the `update` action re-renders `_name` back into the frame (display state).
On **cancel**, the link reloads `show`, which renders the display partial. Both swaps
remove the focused input — so **return focus to the "Edit" trigger** afterward. That focus
contract (focus on enter, return on save/cancel) is owned by
[../../design-accessibility/references/focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md);
implement it, don't improvise it.

## When to pick / not pick

- **Pick inline editing** for quick, low-risk edits of a single field or row where staying
  in context matters — a title, a status, a price cell, a to-do label. It reduces round
  trips and keeps the user oriented.
- **Don't** use it for multi-field forms, anything with complex validation/dependencies, or
  destructive/irreversible changes — route those to a real form page or a modal
  ([modals-dialogs.md](modals-dialogs.md)). Inline editing with many fields becomes a
  cramped, error-prone mini-form.
- **Don't** inline-edit content that several users edit concurrently without a conflict
  story (last-write-wins surprises). Consider optimistic-lock handling or a modal.

## Deep Dive

- **One frame per editable unit.** Use `dom_id(record, :field)` (or `:row`) so each field
  swaps independently and two edits don't collide. The Edit link, the form, and the
  display partial all share that frame id.
- **Focus on enter.** When the edit form mounts, focus the input and place the caret at the
  end (don't select-all unless replacing the whole value is the common case). A Stimulus
  `connect()` is the reliable hook because the frame content arrives after the click.
- **Return focus on exit.** Saving/cancelling removes the input, so focus would fall to
  `<body>`. Restore it to the element that opened the editor (the "Edit" trigger) — capture
  its id before swapping, or move focus to the re-rendered trigger on
  `turbo:frame-load`. Full rule:
  [focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md).
- **Keyboard affordances.** Esc should cancel (mirror the Cancel link), Enter submits the
  single field. Make the trigger a real `<button>`/`<a>` so it's keyboard reachable; never
  a bare `<div onclick>`.
- **Errors stay in the frame.** On a validation failure, re-render the **edit** partial
  (status `422`) into the same frame with the errors shown — keep the user in edit mode.
  The error display itself is [../../design-forms/SKILL.md](../../design-forms/SKILL.md).
- **Announce the save.** A successful inline save is a silent DOM swap; push a status into
  the shared live region so SR users hear "Saved" ([toasts-flash.md](toasts-flash.md) /
  [focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md)).
- **Display affordance.** Make it discoverable that a field is editable (a pencil icon, a
  hover underline) — click-to-edit is invisible otherwise. Keep the edit/display states the
  same height to avoid layout shift on swap.

## Common Pitfalls

- **Input not focused on enter** → user clicks Edit then has to click again to type. Focus
  in `connect()`.
- **Focus dropped on save/cancel** → keyboard user is dumped at page top. Return focus to
  the trigger.
- **Editing the whole page's frame instead of a per-record frame** → editing one row swaps
  all of them, or two edits stomp each other. Scope the frame with `dom_id(record, :field)`.
- **Validation errors trigger a full navigation / blank frame** → respond `422` and
  re-render the edit partial *into the same frame*; don't redirect.
- **Building a full multi-field form inline** → cramped and fragile. Use a modal/form page.
- **`<div onclick>` to enter edit mode** → not keyboard operable. Use a `<button>`/`<a>`.

## Verify

```bash
bin/rails server -d && sleep 3
# the edit response should be a frame whose id matches the display frame, with an input:
curl -fsS "localhost:3000/projects/1/edit" -H "Turbo-Frame: project_1_name" -o /tmp/e.html
grep -qE 'turbo-frame id="project_1_name"' /tmp/e.html && echo "✓ edit renders matching frame"
grep -qE '<input|<textarea' /tmp/e.html && echo "✓ edit form has an input"
grep -q 'data-controller="autofocus"' /tmp/e.html && echo "✓ autofocus wired"
kill "$(cat tmp/pids/server.pid)"
# System test (Turbo needs a JS driver — ../../rails-testing/SKILL.md):
#   click_on "Edit"; assert_selector "input[name='project[name]']"
#   assert_equal "project_name", evaluate_script("document.activeElement.id")  # focused on enter
#   fill_in "project[name]", with: "Renamed"; click_on "Save"
#   assert_text "Renamed"                                   # back to display state
#   # and assert focus RETURNED to the Edit trigger — focus-management-hotwire.md
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
```
