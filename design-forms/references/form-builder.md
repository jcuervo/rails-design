# Form builder

Three ways to build a form: **`form_with` + Tailwind-classed helpers** (the Rails
default — zero deps, full markup control), **simple_form** (DRY label+input+hint+error
wrappers and custom inputs), and a **form object** (an `ActiveModel`/PORO that backs a
multi-model or non-AR form with its own validations). Pick one builder per form and
stay there — don't mix `form_with` field helpers and `simple_form_for` in the same form.
This file owns the *shape* of the form; validations live on the model
([../../rails-models/SKILL.md](../../rails-models/SKILL.md)) and strong params on the
controller ([../../rails-controllers/SKILL.md](../../rails-controllers/SKILL.md)).

## Quick Pattern

**`form_with` + helpers (Recommended)** — full control of markup, so every input/label
carries your design-foundations tokens or kit classes:

```erb
<%# app/views/posts/_form.html.erb %>
<%= form_with model: @post, class: "space-y-6" do |f| %>
  <%= render "shared/error_summary", model: @post %>

  <div>
    <%= f.label :title, class: "block text-sm font-medium text-zinc-900 dark:text-zinc-100" %>
    <%= f.text_field :title, required: true,
          aria: { invalid: @post.errors[:title].any?, describedby: ("title_error" if @post.errors[:title].any?) },
          class: "mt-1 block w-full rounded-md border-zinc-300 dark:border-zinc-700 dark:bg-zinc-800" %>
    <% @post.errors[:title].each do |msg| %>
      <p id="title_error" class="mt-1 text-sm text-red-600 dark:text-red-400"><%= msg %></p>
    <% end %>
  </div>

  <%= f.submit "Save", class: "rounded-md bg-indigo-600 px-4 py-2 text-white" %>
<% end %>
```

**simple_form** — install, then a Tailwind-aware wrapper renders label + input + hint +
error in one call:

```ruby
# Gemfile
gem "simple_form"
# bin/rails generate simple_form:install   # generates config/initializers/simple_form.rb
```
```erb
<%= simple_form_for @post, html: { class: "space-y-6" } do |f| %>
  <%= f.input :title, required: true, hint: "Shown in the page header" %>
  <%= f.input :status, collection: Post.statuses.keys %>
  <%= f.button :submit, "Save" %>
<% end %>
```

**Form object** — a PORO with `ActiveModel` for a form that isn't one AR record (e.g.
sign-up that creates a `User` *and* an `Account`):

```ruby
# app/forms/signup_form.rb
class SignupForm
  include ActiveModel::Model
  include ActiveModel::Attributes

  attribute :email, :string
  attribute :company_name, :string
  validates :email, presence: true, format: { with: URI::MailTo::EMAIL_REGEXP }
  validates :company_name, presence: true

  def save
    return false if invalid?
    # wrap multi-model writes in a transaction
    ActiveRecord::Base.transaction { Account.create!(name: company_name).users.create!(email:) }
  end
end
```
```erb
<%= form_with model: @signup_form, url: signup_path do |f| %>  <%# either builder works over the object %>
```

The form object responds to `model_name`, `errors`, and attribute readers, so
`form_with model:` / `simple_form_for` and the inline-error + summary patterns from
[validation-error-ux.md](validation-error-ux.md) work unchanged.

## When to pick / not pick

- **`form_with` + helpers** — default. You want full control of every class (tokens, kit,
  `dark:` variants), no extra dependency, and the form is small-to-medium. Cost: you
  repeat the label/input/error markup per field (extract a `_field` partial to tame it).
- **simple_form** — large apps with many forms where the repeated label+input+hint+error
  scaffolding is real boilerplate. You get DRY wrappers, custom inputs, and i18n labels —
  at the cost of a dependency, its own DSL, and a wrapper config you must Tailwind-theme.
- **Form object** — the form spans **multiple models**, isn't backed by ActiveRecord at
  all (search, contact, wizard step), or you want validations off the controller/model.
  Add it *with* either builder; it's orthogonal. Skip it for a plain single-record CRUD form.

## Deep Dive

- **Detect the existing style first** (`grep -rlE "simple_form_for|form_with" app/views`).
  If simple_form is used app-wide, build new forms with it; if it's plain `form_with`,
  stay there. A mixed codebase is harder to theme and audit.
- **`form_with` is local and POSTs by default** in Rails 8.1 (`local: true` is the
  default; no `remote:` needed). Turbo intercepts the submit and renders the response —
  this is what makes the 422 re-render in [validation-error-ux.md](validation-error-ux.md)
  work without you wiring AJAX.
- **Tame `form_with` boilerplate with a partial**, not a second builder. A
  `shared/_field` partial taking `form`, `attribute`, `type`, and `hint` gives you
  simple_form-like DRYness while keeping full class control.
- **simple_form wrapper config is the drift-prone part.** The generated
  `config/initializers/simple_form.rb` ships Bootstrap-ish class names; for Tailwind you
  define a custom **wrapper** (and often run `simple_form:install --bootstrap` is *wrong*
  here — use the plain install and rewrite the wrapper, or a community tailwind config).
  Set `config.default_wrapper` and give `wrapper_html`, `label_html`, `input_html`,
  `error_class`, `hint_class` your token classes. **Confirm the wrapper DSL against the
  simple_form version's docs** — the API has shifted across majors.
- **Custom simple_form inputs** live in `app/inputs/*_input.rb` (e.g. a `MoneyInput` or a
  `ToggleInput`); they centralize a repeated input shape. This is simple_form's main
  payoff over raw helpers for big apps.
- **Form objects need `model_name`** for `form_with model:`/route helpers and for the
  param key (`params[:signup_form]`). `ActiveModel::Model` provides it from the class
  name; override with `def self.model_name; ActiveModel::Name.new(self, nil, "Signup"); end`
  if you want a cleaner param key.
- **Keep multi-model writes in a transaction** inside the form object's `#save` so a
  partial failure doesn't leave half-created records.

## Common Pitfalls

- **Mixing builders in one form** — half `f.input` (simple_form) and half `f.text_field`
  (form_with) → inconsistent markup, duplicated/missing wrappers, broken a11y wiring.
  One builder per form.
- **simple_form's default config assuming Bootstrap** → unstyled or wrong-class inputs
  under Tailwind. You must define a Tailwind wrapper; the stock initializer won't match.
- **Form object missing `errors`/`model_name`** → `form_with model:` can't infer the URL
  and inline-error helpers blow up. Include `ActiveModel::Model` (it brings both).
- **Putting validations on the controller** instead of the model or form object → no
  `errors` object to render inline, and untestable. Validations belong on the model
  ([../../rails-models/SKILL.md](../../rails-models/SKILL.md)) or the form object.
- **Calling `save` without checking `valid?`** in a form object → silent partial writes.
  Return early on `invalid?`.

## Verify

```bash
# Which builder is in use (don't introduce a second one):
grep -rlE "simple_form_for" app/views 2>/dev/null && echo "→ simple_form app; build new forms with it"
grep -rlE "form_with" app/views 2>/dev/null | head
# simple_form configured? (initializer + any custom inputs)
ls config/initializers/simple_form*.rb app/inputs 2>/dev/null
# Form objects present?
grep -rlE "include ActiveModel::Model" app 2>/dev/null
# Boot + confirm the form renders a bound label per input (no placeholder-as-label):
bin/rails s -d -p 3001 2>/dev/null; sleep 4
curl -s localhost:3001/posts/new | grep -E "<label[^>]*for=" && echo "✓ bound labels rendered"
kill %1 2>/dev/null
# A system test that submits the form invalid (errors render) then valid (it saves):
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
```
