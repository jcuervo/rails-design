# ERB partials + helpers — and when to graduate

Partials are Rails' zero-dependency way to share UI: `render "shared/button"` with
`locals:`, strict locals for a real interface, and collection rendering for lists.
They're the right call for a handful of shared snippets — and the wrong call once you
need variants, encapsulation, or unit tests. This reference shows the pattern *and* the
graduation line to ViewComponent/Phlex.

## Quick Pattern

**A shared partial with strict locals** — `# locals:` declares the interface (and
defaults), so a missing/typo'd local fails loudly instead of leaking an `nil`:

```erb
<%# app/views/shared/_button.html.erb %>
<%# locals: (label:, variant: "primary", size: "md", **attrs) -%>
<%
  variants = { "primary" => "btn-primary", "ghost" => "btn-ghost", "danger" => "btn-error" }
  sizes    = { "sm" => "btn-sm", "md" => "", "lg" => "btn-lg" }
  classes  = ["btn", variants.fetch(variant), sizes.fetch(size)].reject(&:blank?).join(" ")
%>
<button class="<%= classes %>" <%= tag.attributes(attrs) %>><%= label %></button>
```

**Render it:**

```erb
<%= render "shared/button", label: "Save", variant: "primary" %>
<%= render "shared/button", label: "Delete", variant: "danger", size: "sm" %>
```

**A tiny helper** when the only variation is a class string (no markup to share):

```ruby
# app/helpers/ui_helper.rb
module UiHelper
  def badge_class(tone = :neutral)
    { neutral: "badge", success: "badge badge-success", warn: "badge badge-warning" }.fetch(tone)
  end
end
```

**Collection rendering** — render one partial per item efficiently:

```erb
<%# app/views/products/_product.html.erb renders one product %>
<%= render partial: "products/product", collection: @products %>
<%# shorthand: <%= render @products %> — uses _product.html.erb with a `product` local %>
```

## When to pick / not pick

- **Pick** for a small set of shared snippets where a class+template framework is
  overkill — it's the Rails default with zero deps.
- **Pick** when the markup is mostly static and call sites just fill in text.
- **Not** once you need testable logic, real variants/sizes, or slots → graduate to
  [viewcomponent.md](viewcomponent.md) or [phlex.md](phlex.md).
- **Not** when the same `_button` partial sprouts five `if variant ==` branches and a
  growing locals list — that's the smell that it wants to be a component.

## Deep Dive

- **Strict locals are the interface.** The `<%# locals: (...) %>` magic comment turns a
  partial into a declared API: required locals, defaults, and `**attrs` for pass-through.
  Without it, partials silently accept anything and read undefined locals as `nil`. Always
  declare them for shared UI.
- **`render` shorthands.** `render "shared/button"` infers the path; `render @products`
  infers `_product` + a `product` local; `render partial:, collection:` renders one
  partial per element in a single pass (faster than a manual `each` of `render`).
- **Helpers vs partials.** A helper is right when you're producing a *string* (a class
  list, a formatted value); a partial is right when you're producing *markup*. Don't build
  HTML by string-concatenation in a helper — use a partial or `tag`/`content_tag`.
- **Tokens flow in as utility classes.** Reference token-generated classes
  (`bg-brand-500`, `rounded-card`) from
  [`../../design-foundations/references/tokens-tailwind-config.md`](../../design-foundations/references/tokens-tailwind-config.md);
  wrap UI-kit classes ([ui-kit-daisyui.md](ui-kit-daisyui.md)) inside the partial so call
  sites stay semantic.
- **When to graduate.** Move to ViewComponent/Phlex when you hit any of: (1) you want to
  **unit-test** the component in isolation; (2) variants/sizes/states need a real
  parameterized API instead of a locals soup; (3) you need **slots** for arbitrary content
  regions; (4) the partial accumulates logic that belongs in a Ruby object; (5) you want
  **Lookbook previews** ([lookbook-previews.md](lookbook-previews.md)). Partials can't be
  unit-tested in isolation the way a component class can — that's usually the deciding
  factor.
- **The migration is mechanical.** A strict-locals partial maps almost 1:1 to a component
  constructor: required locals → keyword args, the `variants`/`sizes` hashes → frozen
  constants, the markup → the sidecar template or `view_template`.

## Common Pitfalls

- **No strict locals** → typos read as `nil` and render blank; views silently pass
  unexpected locals. Add the `# locals:` comment.
- **Logic creep** — branching, computed classes, and data massaging piling up in `<% %>`
  scriptlets is the graduation signal, not something to push further.
- **`render` in a loop** (`@products.each { render … }`) instead of `collection:` →
  per-item overhead; use the collection form.
- **Helpers that build markup by string concat** → unescaped/invalid HTML; use `tag`,
  `content_tag`, or a partial.
- **Re-implementing Turbo/Stimulus** in a partial — that wiring is
  [`../../rails-hotwire/SKILL.md`](../../rails-hotwire/SKILL.md)'s; the partial owns markup
  + classes.

## Verify

```bash
# Partials render through a controller/view test (they can't be unit-tested in isolation
# like components — that gap is itself the graduation signal):
cat > test/integration/shared_button_test.rb <<'RUBY'
require "test_helper"
class SharedButtonTest < ActionDispatch::IntegrationTest
  test "button partial renders a variant" do
    get root_path
    assert_response :success
    assert_select "button.btn"   # adjust the page/selector to where the partial renders
  end
end
RUBY
bin/rails test test/integration 2>/dev/null || bundle exec rspec spec/requests
# Boot + eyeball the rendered snippet in a real page:
bin/rails server -d && sleep 3
curl -fsS localhost:3000/ -o /tmp/p.html && grep -qE "btn" /tmp/p.html && echo "✓ partial renders in page"
kill "$(cat tmp/pids/server.pid)"
```
