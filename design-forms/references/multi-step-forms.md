# Multi-step (wizard) forms

A long form split into ordered steps with a **progress indicator**, state **persisted
between steps** (session, hidden fields, or a draft record), **per-step validation**, and
**back/next** navigation — without ever asking for the same thing twice (WCAG 2.2 §3.3.7
redundant entry). Each step can be its own `<turbo-frame>` so only the step swaps. The
error UX per step is [validation-error-ux.md](validation-error-ux.md); the a11y rules are
[form-accessibility.md](form-accessibility.md); validations live on the model or a form
object ([../../rails-models/SKILL.md](../../rails-models/SKILL.md),
[form-builder.md](form-builder.md)).

## Quick Pattern

**A step controller that validates the current step and advances** (draft-record approach
— survives refresh and lets the user resume):

```ruby
# app/controllers/onboarding_controller.rb
STEPS = %w[account profile review].freeze

def show
  @draft = current_user.onboarding_draft || current_user.create_onboarding_draft
  @step  = params[:step].presence_in(STEPS) || STEPS.first
end

def update
  @draft = current_user.onboarding_draft
  @step  = params[:step]
  @draft.assign_attributes(draft_params)
  if @draft.valid?(@step.to_sym)            # validate only this step's attributes
    @draft.save!(validate: false)
    redirect_to onboarding_path(step: STEPS[STEPS.index(@step) + 1])
  else
    render :show, status: :unprocessable_entity   # 422 → Turbo re-renders the step with errors
  end
end
```

```ruby
# app/models/onboarding_draft.rb — per-step validation contexts
validates :email,     presence: true, on: :account
validates :full_name, presence: true, on: :profile
```

**Progress indicator + back/next**, with the step in its own frame:

```erb
<%# app/views/onboarding/show.html.erb %>
<nav aria-label="Progress" class="mb-6">
  <ol class="flex gap-2">
    <% OnboardingController::STEPS.each_with_index do |step, i| %>
      <li aria-current="<%= "step" if step == @step %>"
          class="<%= step == @step ? "font-semibold text-indigo-600" : "text-zinc-400" %>">
        <%= i + 1 %>. <%= step.titleize %>
      </li>
    <% end %>
  </ol>
</nav>

<turbo-frame id="wizard_step">
  <%= form_with model: @draft, url: onboarding_path(step: @step), method: :patch do |f| %>
    <%= render "shared/error_summary", model: @draft %>
    <%= render "onboarding/#{@step}", f: f %>   <%# the fields for this step %>

    <div class="mt-6 flex justify-between">
      <% if (prev = OnboardingController::STEPS[OnboardingController::STEPS.index(@step) - 1]) && @step != OnboardingController::STEPS.first %>
        <%= link_to "Back", onboarding_path(step: prev), class: "text-sm" %>
      <% end %>
      <%= f.submit "Continue", class: "rounded-md bg-indigo-600 px-4 py-2 text-white" %>
    </div>
  <% end %>
</turbo-frame>
```

## When to pick / not pick

- **Split into steps** when the form is long, has logically distinct sections (account →
  profile → billing), or progressive disclosure reduces abandonment. Each step should be
  short enough to feel like quick progress.
- **Keep it one page** when the form is short or fields are interdependent (users need to
  see everything at once). A wizard adds state and navigation cost — don't impose it on a
  five-field form.
- **State store — pick by lifetime:** **hidden fields** for a 2–3 step throwaway flow (no
  persistence, lost on refresh); **session** for a short flow that should survive a step
  reload but not a logout; a **persisted draft record** when the user must be able to
  leave and resume, or you need server-side per-step validation across requests
  (recommended for real onboarding/checkout).

## Deep Dive

- **Per-step validation via contexts.** Define validations `on: :account`, `on: :profile`
  and call `valid?(:account)` so step 1 doesn't fail on step 3's required fields. With a
  form object, give each step its own validate group or a method. The model/object owns
  the rules ([../../rails-models/SKILL.md](../../rails-models/SKILL.md)); this skill owns
  *when* you run them.
- **Save partial, validate scoped.** `save!(validate: false)` persists the draft between
  steps even though the whole record isn't valid yet; you gate progress with the scoped
  `valid?(step)`. Run full validation at the final "review/submit" step before promoting
  the draft to the real record(s).
- **Redundant entry (WCAG 2.2 §3.3.7) — don't ask twice.** Carry forward anything already
  known: prefill from the draft/session, from the user's account, or with `autocomplete`.
  If a later step needs the email from step 1, show it (read-only) — don't re-prompt. The
  criterion explicitly covers multi-step processes.
- **Progress indicator semantics.** Use an ordered list in a labelled `<nav aria-label="Progress">`,
  mark the active step with `aria-current="step"`. Don't convey "done/current/upcoming"
  with color alone — pair with text/number/icon (WCAG 1.4.1).
- **Turbo Frame per step** (`<turbo-frame id="wizard_step">`) means a step's 422 response
  re-renders only the step, focus stays in the frame, and back/next links targeting the
  frame swap without a full navigation. Plain (frameless) wizards just redirect between
  step URLs — simpler, full page each time. Frame mechanics:
  [../../rails-hotwire/SKILL.md](../../rails-hotwire/SKILL.md).
- **Linear vs free navigation.** Decide whether users can jump back to a completed step
  (let them — good for editing) and whether they can skip ahead (usually no, until the
  prior step validates). Disable/hide forward links to unvalidated steps.
- **Focus on step change.** After a Turbo swap, move focus to the new step's heading or
  first field so keyboard/screen-reader users aren't stranded at the top
  ([../../design-accessibility/references/focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md)).
- **Resumability + cleanup.** A draft record lets users return later; add a `completed_at`
  and a background sweep for abandoned drafts. Session-backed state needs no cleanup but
  evaporates on session end.

## Common Pitfalls

- **Validating the whole record on step 1** → fails on fields the user hasn't reached.
  Scope with validation contexts (`valid?(:step)`).
- **Re-asking for known data** (WCAG 3.3.7) → fix by prefilling from the draft/account and
  carrying values forward read-only.
- **Losing state on refresh** because it lived only in hidden fields → use session or a
  draft record for any flow longer than a couple of throwaway steps.
- **Progress shown by color only** → add the step number/label and `aria-current`.
- **No focus move on step change** → keyboard users restart at the page top each step.
  Focus the new step's heading.
- **Promoting the draft before final validation** → half-valid real records. Run full
  validation at the review step, then create the real model(s) in a transaction.
- **Letting users deep-link past unvalidated steps** → broken state. Gate forward
  navigation on the prior step being valid.

## Verify

```bash
# Per-step validation contexts exist (not a single all-or-nothing validation):
grep -rnE "on: :|valid\?\(" app/models app/forms 2>/dev/null | head
# Controller re-renders the step with 422 on invalid:
grep -rnE "unprocessable_(entity|content)" app/controllers 2>/dev/null && echo "✓ step errors re-render"
# Progress nav is labelled and marks the current step (not color-only):
bin/rails s -d -p 3001 2>/dev/null; sleep 4
curl -s "localhost:3001/onboarding?step=profile" | grep -E "aria-label=\"Progress\"|aria-current" \
  && echo "✓ accessible progress indicator"
kill %1 2>/dev/null
# System test: complete step 1 → step 2 prefills carried-forward data (no re-entry);
# submit a step invalid → it re-renders with errors and keeps prior steps' data;
# finish → the real record is created.
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
```
