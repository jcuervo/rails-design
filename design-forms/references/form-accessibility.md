# Form accessibility

The form-side accessibility essentials, **implemented** — bound labels, text-conveyed
required, `aria-describedby` + `aria-invalid` errors, a focusable error summary,
`<fieldset>/<legend>` groups, and `autocomplete`. This file applies the rules to forms; it
does **not** re-document WCAG. The canonical checklist is
[../../design-accessibility/references/wcag-checklist.md](../../design-accessibility/references/wcag-checklist.md),
how to verify with assistive tech is
[../../design-accessibility/references/screen-reader-testing.md](../../design-accessibility/references/screen-reader-testing.md),
and the ARIA primitives are
[../../design-accessibility/references/aria-patterns.md](../../design-accessibility/references/aria-patterns.md).
The error *UX flow* (422 re-render, summary focus) is
[validation-error-ux.md](validation-error-ux.md).

## Quick Pattern

A fully accessible field — bound label, text-required, described hint + error,
`aria-invalid` toggled — plus a grouped radio set:

```erb
<div>
  <%= f.label :email, class: "block text-sm font-medium" do %>
    Email <span class="text-zinc-500">(required)</span>   <%# required in TEXT, not color %>
  <% end %>
  <%= f.email_field :email, id: "user_email", required: true, autocomplete: "email",
        aria: { invalid: @user.errors[:email].any?,
                describedby: "user_email_help#{' user_email_error' if @user.errors[:email].any?}" },
        class: "mt-1 block w-full rounded-md" %>
  <p id="user_email_help" class="mt-1 text-sm text-zinc-500">Your sign-in address.</p>
  <% @user.errors[:email].each do |msg| %>
    <p id="user_email_error" class="mt-1 text-sm text-red-600"><%= msg %></p>
  <% end %>
</div>

<fieldset class="mt-6">
  <legend class="text-sm font-medium">Notification frequency</legend>
  <% %w[daily weekly never].each do |opt| %>
    <label class="flex items-center gap-2">
      <%= f.radio_button :frequency, opt %> <%= opt.titleize %>
    </label>
  <% end %>
</fieldset>
```

The error **summary** that receives focus on an invalid submit is in
[validation-error-ux.md](validation-error-ux.md) — reuse that partial; don't duplicate it.

## When to pick / not pick

- These are **not optional** — every form ships them. There's no "pick"; there's only
  *implement now* vs *fail an audit later*.
- **Defer, don't re-derive.** For the contrast ratio, target-size, focus-visible, and
  keyboard rules a form inherits, link to
  [../../design-accessibility/references/wcag-checklist.md](../../design-accessibility/references/wcag-checklist.md)
  rather than restating them here. This file is the form-specific *application* of that
  canon.

## Deep Dive — the form a11y rules, applied

- **Every field has a bound `<label for>`.** Rails `f.label :attr` emits `for` matching the
  input's `id` automatically — keep them paired. **Never use a placeholder as the label**
  (it vanishes on input, fails contrast, and AT may ignore it). A visually hidden label
  (`class="sr-only"`) is fine when the design omits a visible one (e.g. a search box).
- **Required in text, not color.** Convey "required" with the word "(required)" (or an
  explained `*` legend), plus the native `required` attribute — not red alone (WCAG 1.4.1).
  Prefer marking the *few optional* fields if most are required.
- **Errors via `aria-describedby` + `aria-invalid`.** On a field with errors, set
  `aria-invalid="true"` and add the error element's `id` to `aria-describedby` (space-
  separated, alongside any hint id). Screen readers then read the field, its hint, and its
  error together. Remove `aria-invalid`/the error id when the field is valid.
- **Error summary receives focus.** On an invalid submit, render a summary container with
  `role="alert"` + `tabindex="-1"` and move focus to it so the failure is announced and
  keyboard users land on the list of errors; its links jump to each field. Implementation +
  the Stimulus focus call: [validation-error-ux.md](validation-error-ux.md); focus across
  Turbo swaps:
  [../../design-accessibility/references/focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md).
- **`<fieldset>/<legend>` for radio & checkbox groups.** A radio set or related checkbox
  group needs a `<fieldset>` with a `<legend>` stating the group's question; otherwise each
  option reads without context. One `<label>` per option, bound to that option's input.
- **`autocomplete` on personal fields.** Set the correct token (`email`, `name`, `tel`,
  `current-password`, `new-password`, `one-time-code`, address tokens) — WCAG 1.3.5, and it
  enables autofill/password managers, which also supports accessible authentication (3.3.8).
- **Don't trap or surprise.** Changing a field or selecting an option must not auto-submit
  or jump context without warning (WCAG 3.2.2). Keep focus order matching DOM order.
- **Target size & focus visibility** on submit buttons, checkboxes, the show/hide toggle,
  and clear "×" controls follow the canonical rules (≥24×24px, visible focus ring) —
  [../../design-accessibility/references/wcag-checklist.md](../../design-accessibility/references/wcag-checklist.md).

## Common Pitfalls

- **Placeholder-as-label** → unlabeled field once typing starts. Always a real (possibly
  `sr-only`) `<label>`.
- **Required shown only by color** (red asterisk, red border) → invisible to color-blind
  and AT users. Add the word "required" / an explained legend, and the `required` attribute.
- **Error text present but no `aria-invalid` / `aria-describedby`** → AT users hear a normal
  field with no error. Toggle both when errors render.
- **Summary not focusable / not `role="alert"`** → submit failure goes unannounced. Give it
  `tabindex="-1"` + `role="alert"` and focus it.
- **Radio/checkbox group with no `<fieldset>/<legend>`** → the question is lost. Group it.
- **`aria-describedby` pointing at an id that isn't rendered** (e.g. error id present when
  there's no error) → broken/empty description. Only include the error id when the error
  exists.
- **Re-documenting WCAG here** → drift from the canonical skill. Link to
  `../../design-accessibility/` and keep this file form-specific.

## Verify

```bash
# Boot and assert the form-a11y markup is present:
bin/rails s -d -p 3001 2>/dev/null; sleep 4
html=$(curl -s localhost:3001/users/new)
echo "$html" | grep -E "<label[^>]*for=" && echo "✓ bound labels (no placeholder-as-label)"
echo "$html" | grep -Eiq "required"        && echo "✓ required conveyed in text"
echo "$html" | grep -E "aria-describedby"  && echo "✓ hints/errors wired to inputs"
echo "$html" | grep -E "<fieldset" && echo "✓ grouped controls use fieldset/legend"
echo "$html" | grep -E "autocomplete="     && echo "✓ autocomplete set on fields"
# After an invalid submit, the field carries aria-invalid and a focusable summary appears:
echo "$html" | grep -E "aria-invalid|role=\"alert\"" && echo "✓ error a11y wiring"
kill %1 2>/dev/null
# axe in a system test catches missing labels, unassociated descriptions, bad groups:
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
# Manual (canonical method → ../../design-accessibility/references/screen-reader-testing.md):
#  with a screen reader, each field announces LABEL + REQUIRED + HINT, an invalid submit
#  announces the error count and reads each field's error, and focus lands on the summary.
```
