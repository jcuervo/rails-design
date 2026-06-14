# Input patterns

Label layout (**stacked** Recommended, floating, inline) and the accessible markup for the
inputs Rails forms actually use: text, select, file upload, date, password (show/hide),
search, and OTP. Every pattern keeps a bound `<label>`, wires help text with
`aria-describedby`, and groups related controls in a `<fieldset>`. Build these from
`../../design-components/SKILL.md` using `../../design-foundations/SKILL.md` tokens; the
canonical a11y rules they implement are [form-accessibility.md](form-accessibility.md).

## Quick Pattern

**Stacked label + input + help text (Recommended layout):**

```erb
<div>
  <%= f.label :email, class: "block text-sm font-medium text-zinc-900 dark:text-zinc-100" %>
  <%= f.email_field :email, autocomplete: "email", required: true,
        aria: { describedby: "email_help" },
        class: "mt-1 block w-full rounded-md border-zinc-300 dark:border-zinc-700 dark:bg-zinc-800" %>
  <p id="email_help" class="mt-1 text-sm text-zinc-500">We'll never share it.</p>
</div>
```

**Select:**

```erb
<%= f.label :status %>
<%= f.select :status, Post.statuses.keys, { include_blank: "Choose…" },
      class: "mt-1 block w-full rounded-md border-zinc-300 dark:border-zinc-800" %>
```

**File upload** (Active Storage internals → [../../rails-storage/SKILL.md](../../rails-storage/SKILL.md)):

```erb
<%= f.label :avatar %>
<%= f.file_field :avatar, accept: "image/png,image/jpeg",
      class: "mt-1 block w-full text-sm file:mr-4 file:rounded-md file:border-0 file:bg-indigo-50 file:px-4 file:py-2" %>
```

**Password with show/hide** (Stimulus toggles the `type`; the button is a real `<button>`
with `aria-pressed`):

```erb
<div data-controller="password" class="relative">
  <%= f.label :password %>
  <%= f.password_field :password, autocomplete: "current-password",
        data: { password_target: "input" }, class: "mt-1 block w-full rounded-md pr-10" %>
  <button type="button" data-action="password#toggle" aria-pressed="false"
          aria-label="Show password" class="absolute right-2 top-8">👁</button>
</div>
```
```js
// app/javascript/controllers/password_controller.js
import { Controller } from "@hotwired/stimulus"
export default class extends Controller {
  static targets = ["input"]
  toggle(e) {
    const show = this.inputTarget.type === "password"
    this.inputTarget.type = show ? "text" : "password"
    e.currentTarget.setAttribute("aria-pressed", show)
    e.currentTarget.setAttribute("aria-label", show ? "Hide password" : "Show password")
  }
}
```

**Search:**

```erb
<%= f.label :q, "Search", class: "sr-only" %>
<%= f.search_field :q, autocomplete: "off", placeholder: "Search posts…", class: "rounded-md" %>
```

**OTP / one-time code — must allow paste** (WCAG 2.2 §3.3.8 accessible authentication):

```erb
<%= f.label :otp, "One-time code" %>
<%= f.text_field :otp, inputmode: "numeric", autocomplete: "one-time-code",
      pattern: "[0-9]*", maxlength: 6, class: "tracking-[0.5em] text-center rounded-md" %>
```

## When to pick / not pick (label layout)

- **Stacked** (label above input) — **Recommended**. Most scannable, wraps cleanly on
  mobile, never collides with the input, accessible by default. The safe default for
  almost every form.
- **Floating** (label starts as placeholder, animates up on focus/fill) — compact and
  modern. Risky: the field looks empty until focused, the resting label can read as a
  placeholder, and low-contrast animated labels fail WCAG. Use only with a real `<label>`
  (never a placeholder standing in) and tested contrast in both states.
- **Inline / horizontal** (label beside input) — dense desktop settings/filter rows where
  vertical space is tight. Weak on narrow screens (must stack at a breakpoint) and harder
  to align with variable-length labels.

## Deep Dive

- **Help text wiring.** Put hint copy in an element with an `id`, and point the input's
  `aria-describedby` at it. If a field has *both* a hint and an error, describe both:
  `aria-describedby="email_help email_error"` (space-separated). Errors:
  [validation-error-ux.md](validation-error-ux.md).
- **`autocomplete` is not optional.** Set the right token on personal fields (`email`,
  `name`, `tel`, `street-address`, `current-password`, `new-password`, `one-time-code`) —
  WCAG 1.3.5, and it makes password managers and browser autofill work (which directly
  helps §3.3.8). Use `off` only where autofill genuinely shouldn't fire.
- **OTP — allow paste, support managers.** `autocomplete="one-time-code"` lets iOS/Safari
  offer the SMS code; `inputmode="numeric"` brings up the number pad. If you build a
  split per-digit input, you **must** still handle a pasted 6-char string into the first
  box — never block paste (a §3.3.8 failure). A single field is the safest pattern.
- **Date inputs.** Native `f.date_field` (`type="date"`) gives a free accessible picker and
  keyboard entry; it submits ISO `yyyy-mm-dd`. Rails' `date_select` (three dropdowns) is
  more verbose and clunkier for users — prefer `date_field` unless you need partial dates.
  A JS date-picker is a last resort and must stay keyboard-operable and labelled.
- **File upload + Active Storage.** `f.file_field` is the UI; the attachment, direct
  upload, validation, and variants are Active Storage —
  [../../rails-storage/SKILL.md](../../rails-storage/SKILL.md). Style the native control
  with Tailwind's `file:` variant; set `accept` and (for direct upload) `direct_upload: true`.
  Show selected filename/size and progress for large files. Keep the `<input type="file">`
  itself — don't replace it with a non-focusable `<div>`.
- **Select vs combobox.** A plain `<select>` is accessible for free and is the default for
  a bounded list. Reach for a searchable combobox only for long lists; if you do, it's a
  custom widget needing full ARIA + keyboard support
  ([../../design-accessibility/references/aria-patterns.md](../../design-accessibility/references/aria-patterns.md)).
- **Search field.** `type="search"` gives a native clear button and the right keyboard;
  if the label is visually redundant next to a search icon, keep it as `sr-only` (never
  drop it). For live/Hotwire search wiring, that's `../../rails-hotwire/SKILL.md`.
- **Password show/hide** must be a real `<button type="button">` (not a `<div>`), toggle
  `aria-pressed`, and update its accessible name. Never block paste into password fields.
- **Spacing & grouping with fieldsets.** Wrap related controls (a radio set, an address
  block) in `<fieldset>` with a `<legend>` — the legend names the group for screen readers
  and visually. Space fields with a consistent vertical rhythm (`space-y-6`) from your
  foundations spacing scale, not ad-hoc margins.

## Common Pitfalls

- **Placeholder used as the label** (especially in floating designs) → disappears on
  input, fails contrast, unlabeled for AT. Always a real `<label>`.
- **Blocking paste in OTP/password fields** → WCAG 2.2 §3.3.8 failure and a usability
  wall. Allow paste; support `one-time-code`/password-manager autofill.
- **Per-digit OTP boxes that only accept one keystroke each** → a pasted code goes
  nowhere. Distribute a pasted string across the boxes, or use one field.
- **Hint text not referenced by `aria-describedby`** → sighted-only help; AT users miss it.
  Wire every hint (and error) to the input.
- **Missing `autocomplete`** on email/name/password fields → no autofill, fails 1.3.5,
  weakens accessible auth. Add the right tokens.
- **Radio/checkbox groups without `<fieldset>/<legend>`** → the group's question is lost;
  each option reads label-less. Group them.
- **Replacing native `<select>`/`<input type=file>` with un-focusable custom markup** →
  breaks keyboard and AT. Keep the native control or fully re-implement its semantics.

## Verify

```bash
# Every input has a bound label; no placeholder-as-label:
bin/rails s -d -p 3001 2>/dev/null; sleep 4
curl -s localhost:3001/users/new \
  | grep -E "<label[^>]*for=" && echo "✓ bound labels"
# autocomplete present on personal fields; OTP allows the code token:
curl -s localhost:3001/users/new | grep -E "autocomplete=\"(email|current-password|one-time-code)\"" \
  && echo "✓ autocomplete tokens set"
kill %1 2>/dev/null
# Manual: keyboard-only — Tab reaches every input incl. file upload & the password
# show/hide button; the toggle flips type and updates its name; pasting a 6-char code
# into the OTP field fills it. Screen reader announces each label + its hint.
# axe in a system test catches missing labels / unassociated descriptions:
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
```
