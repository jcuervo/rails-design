# Validation & error UX

The Rails-native error experience: an invalid submit makes the controller **re-render the
same form with `@model.errors` and HTTP 422**, so Turbo replaces the form inline — no full
reload, user input kept. Show the message **inline at each field** *and* an **error
summary at the top** that focuses/links the first error. Client-side HTML5/Stimulus hints
are a nicety before submit, but the **server is always the source of truth**. This file
owns the form-side UX; the Turbo response status is
[../../rails-hotwire/SKILL.md](../../rails-hotwire/SKILL.md), the validations are
[../../rails-models/SKILL.md](../../rails-models/SKILL.md), and the canonical a11y rules
are [form-accessibility.md](form-accessibility.md).

## Quick Pattern

**Controller — re-render with 422 on invalid** (the Turbo contract):

```ruby
# app/controllers/posts_controller.rb
def create
  @post = Post.new(post_params)
  if @post.save
    redirect_to @post, notice: "Saved"
  else
    render :new, status: :unprocessable_entity   # 422 → Turbo replaces the <form> inline
  end
end
```

`:unprocessable_entity` is the symbol for **HTTP 422**. Rails 8.1 / Rack 3.1 also accept
`:unprocessable_content` (422 was renamed "Unprocessable Content" in the HTTP spec); both
map to 422. **Confirm which symbol your Rack version expects** — older apps only know
`:unprocessable_entity`. The status is what matters: without 422, Turbo treats the
response as a non-error and won't swap the form in.

**Error summary partial — focusable, links each error:**

```erb
<%# app/views/shared/_error_summary.html.erb — locals: model %>
<% if model.errors.any? %>
  <div tabindex="-1" role="alert" data-controller="error-summary"
       class="rounded-md border border-red-300 bg-red-50 p-4 dark:bg-red-950/40">
    <h2 class="text-sm font-semibold text-red-800 dark:text-red-200">
      <%= pluralize(model.errors.count, "error") %> stopped this form from saving:
    </h2>
    <ul class="mt-2 list-disc pl-5 text-sm text-red-700 dark:text-red-300">
      <% model.errors.each do |error| %>
        <li><a href="#<%= "#{model.model_name.param_key}_#{error.attribute}" %>"><%= error.full_message %></a></li>
      <% end %>
    </ul>
  </div>
<% end %>
```
```js
// app/javascript/controllers/error_summary_controller.js — move focus to the summary on render
import { Controller } from "@hotwired/stimulus"
export default class extends Controller { connect() { this.element.focus() } }
```

**Inline at the field** (mirror the `aria-invalid` + `aria-describedby` wiring from
[form-accessibility.md](form-accessibility.md)):

```erb
<%= f.text_field :title, id: "post_title",
      aria: { invalid: @post.errors[:title].any?,
              describedby: ("post_title_error" if @post.errors[:title].any?) } %>
<% @post.errors[:title].each do |msg| %>
  <p id="post_title_error" class="mt-1 text-sm text-red-600 dark:text-red-400"><%= msg %></p>
<% end %>
```

## When to pick / not pick

- **Server-rendered via Turbo (422)** — default for any Hotwire app. Real validation on
  the server, inline re-render, kept input, no reload. The only correct choice when the
  rules depend on the database (uniqueness, associations).
- **Client hints (HTML5 / Stimulus)** — add *on top* for instant feedback (required,
  email format, min length) so users don't round-trip for obvious mistakes. Never the
  source of truth: a user can bypass them, so the server must still validate.
- **Full-page reload** — only for a non-Turbo app, or a deliberately classic flow. Simple
  to reason about, but loses scroll position and any unsaved sibling state, and feels
  jarring. Avoid in a Hotwire app.

## Deep Dive

- **Why 422 specifically:** Turbo Drive submits the form, and on a **422** (or 5xx) it
  renders the response body in place of the page/frame instead of following it as a
  navigation. A `200` on an invalid submit makes Turbo think it succeeded — the form won't
  update and errors vanish. This is the single most common "errors don't show" bug. Detail:
  [../../rails-hotwire/SKILL.md](../../rails-hotwire/SKILL.md).
- **Inline *and* summary, not one or the other.** The summary gives an overview + a jump
  target and is what you focus after render (so screen-reader and keyboard users land on
  it); the inline message sits where the fix happens. WCAG 3.3.1/3.3.3 want the error
  named in text and tied to its field.
- **Move focus to the summary, not the first field.** Focusing the summary (a `tabindex="-1"`
  container with `role="alert"`) announces the count and lets the user read all errors;
  the summary's links then jump to each field. Focus management for Turbo swaps:
  [../../design-accessibility/references/focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md).
- **Anchor ids must match.** The summary link `href="#post_title"` must equal the input's
  `id`. Use `"#{model.model_name.param_key}_#{attribute}"` on both sides so they never drift.
- **Turbo Frames scope the swap.** If the form lives in a `<turbo-frame>`, the 422 response
  only needs to re-render that frame's content — smaller payload, focus stays local. Plain
  `form_with` (no frame) replaces the whole `<body>` matched region.
- **Keep the user's input.** Re-rendering `@post` (the unsaved, invalid instance) preserves
  every entered value automatically — never rebuild a blank form on error.
- **Client hints stay honest:** native `required`/`type="email"`/`pattern` give free
  bubble messages; a Stimulus controller can show nicer inline hints on `blur`. Either way
  the controller still runs `@model.valid?` server-side.
- **Flash vs inline.** A top flash ("Couldn't save") is optional and coarse; the inline +
  summary errors are the real UX. Don't rely on a flash alone to convey *which* field failed.

## Common Pitfalls

- **Returning `200`/redirect on invalid** → Turbo ignores it; errors never appear. Must be
  `status: :unprocessable_entity` (422).
- **Rendering errors but not focusing the summary** → screen-reader/keyboard users don't
  know the submit failed. Give the summary `tabindex="-1"` + `role="alert"` and focus it.
- **Summary link anchors that don't match input ids** → "jump to error" goes nowhere. Build
  both from the same `param_key_attribute` string.
- **Trusting client validation only** → bypassable; data integrity rules (uniqueness,
  presence of associated records) can't run in the browser. Always server-validate.
- **`role="alert"` region inserted with content already in it on a Turbo Stream** → may not
  re-announce. For stream-driven errors, render the empty region first or use a polite live
  region ([../../design-accessibility/references/aria-patterns.md](../../design-accessibility/references/aria-patterns.md)).
- **Rebuilding a fresh model on error** → wipes the user's input. Re-render the same invalid
  instance.

## Verify

```bash
# Controllers re-render with 422 on invalid (the Turbo contract):
grep -rnE "status: :unprocessable_(entity|content)|status: 422" app/controllers 2>/dev/null \
  && echo "✓ invalid submit returns 422"
# Confirm the symbol your Rack version accepts (older Rack only knows :unprocessable_entity):
ruby -e 'require "rack"; puts Rack::Utils::SYMBOL_TO_STATUS_CODE.slice(:unprocessable_entity, :unprocessable_content).inspect' 2>/dev/null
# Boot + curl an invalid submit shape: the field carries aria-invalid when errors render:
bin/rails s -d -p 3001 2>/dev/null; sleep 4
curl -s localhost:3001/posts/new | grep -E "error_summary|role=\"alert\"" && echo "✓ summary partial wired"
kill %1 2>/dev/null
# System test (needs a JS driver for Turbo — ../../rails-testing/): submit invalid → inline
# message + summary appear, focus on the summary, input kept; submit valid → it saves.
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
```
