# ViewComponent — a testable component library

ViewComponent gives each design-system primitive a Ruby class plus an ERB sidecar
template, so variants/sizes are constructor params, structure is slots, and every
component is unit-testable and previewable in isolation. It's the **Recommended**
architecture for a real design system. The base view-layer pick is owned by
[`../../rails-hotwire/SKILL.md`](../../rails-hotwire/SKILL.md); this reference applies
the design-system lens on top.

## Quick Pattern

**Install** (confirm the current gem version/generator against the ViewComponent docs
for your release):

```bash
bundle add view_component
bin/rails generate component Button label variant size   # → class + sidecar template + test
```

**Component class** — variants/sizes are initializer params, defaults live in one place:

```ruby
# app/components/button_component.rb
class ButtonComponent < ViewComponent::Base
  VARIANTS = { primary: "btn-primary", ghost: "btn-ghost", danger: "btn-error" }.freeze
  SIZES    = { sm: "btn-sm", md: "", lg: "btn-lg" }.freeze

  renders_one :leading_icon   # optional slot

  def initialize(label: nil, variant: :primary, size: :md, **attrs)
    @label   = label
    @variant = VARIANTS.fetch(variant)
    @size    = SIZES.fetch(size)
    @attrs   = attrs
  end

  def classes
    ["btn", @variant, @size].reject(&:blank?).join(" ")
  end
end
```

```erb
<%# app/components/button_component.html.erb %>
<button class="<%= classes %>" <%= tag.attributes(@attrs) %>>
  <%= leading_icon if leading_icon? %>
  <%= @label || content %>
</button>
```

**Render it** from any view — the call site stays semantic:

```erb
<%= render ButtonComponent.new(label: "Save", variant: :primary) %>
<%= render(ButtonComponent.new(variant: :ghost, size: :sm)) do %>Cancel<% end %>
```

## When to pick / not pick

- **Pick** when you're building a design system that needs encapsulation, unit tests,
  slots, and first-class Lookbook previews — the common case, and why it's Recommended.
- **Pick** when components carry real logic (computed classes, conditional slots) you
  want to test without booting a full page.
- **Not** if the team wants Ruby-all-the-way with no template files → [phlex.md](phlex.md).
- **Not** for a handful of static snippets where a class+template is overkill →
  [erb-partials.md](erb-partials.md) (and graduate later).

## Deep Dive

- **Class + sidecar template.** `app/components/button_component.rb` pairs with
  `button_component.html.erb` in the same dir. The class is the API (params, computed
  classes); the template is the markup. Keep logic in the class, not the ERB.
- **Slots over params for markup.** `renders_one :header` / `renders_many :items` let
  call sites pass blocks of arbitrary content; use slots for "stuff goes here", params
  for scalar config (variant/size/disabled). See [component-anatomy.md](component-anatomy.md)
  for the variants-vs-slots line.
- **Variants/sizes as lookups, not branches.** A frozen `VARIANTS` hash with `fetch`
  raises on an unknown variant (fail fast) and keeps the class list declarative — far
  better than a chain of `if variant == :primary`.
- **Class merging.** Accept caller `class:` and merge with the component's defaults via a
  token/`class_names` helper so call sites can extend without forking the component —
  pattern in [component-anatomy.md](component-anatomy.md).
- **Wrap UI-kit classes, don't leak them.** Put daisyUI's `btn btn-primary`
  ([ui-kit-daisyui.md](ui-kit-daisyui.md)) or Flowbite's classes
  ([ui-kit-flowbite.md](ui-kit-flowbite.md)) *inside* the component so swapping kits is a
  one-file change, not a find-replace across views.
- **Tokens flow in via Tailwind utilities.** Components reference token-generated classes
  (`bg-brand-500`, `rounded-card`) from
  [`../../design-foundations/references/tokens-tailwind-config.md`](../../design-foundations/references/tokens-tailwind-config.md);
  the component never hardcodes hex.
- **Previews are living docs.** Generate a Lookbook preview per component so each
  variant/state is browsable and reviewable — [lookbook-previews.md](lookbook-previews.md).
- **A11y at the source.** Bake correct semantics, names, and focus styles into the
  primitive so every call site inherits them — audit against
  [`../../design-accessibility/SKILL.md`](../../design-accessibility/SKILL.md); don't
  re-derive ARIA here.

## Common Pitfalls

- **Logic in the template.** Computing class strings or branching in ERB makes it
  untestable; move it to a method on the class and test that.
- **A component per variant** (`PrimaryButtonComponent`, `GhostButtonComponent`) →
  duplication. One component, a `variant:` param — [component-anatomy.md](component-anatomy.md).
- **Swallowing the caller's `class:`** so call sites can't extend styling → accept and
  merge it.
- **Skipping the unit test** the generator scaffolds — the testability is the whole point
  of choosing ViewComponent.
- **Re-implementing Turbo/Stimulus wiring** inside the component — the behavior plumbing
  belongs to [`../../rails-hotwire/SKILL.md`](../../rails-hotwire/SKILL.md); the component
  owns the markup and classes.

## Verify

```bash
# Unit test renders the component and its variants in isolation:
cat > test/components/button_component_test.rb <<'RUBY'
require "test_helper"
class ButtonComponentTest < ViewComponent::TestCase
  def test_renders_primary
    render_inline(ButtonComponent.new(label: "Save", variant: :primary))
    assert_selector "button.btn.btn-primary", text: "Save"
  end

  def test_unknown_variant_raises
    assert_raises(KeyError) { ButtonComponent.new(variant: :bogus) }
  end
end
RUBY
bin/rails test test/components 2>/dev/null || bundle exec rspec spec/components
# Then eyeball every variant/size in Lookbook (lookbook-previews.md) and confirm it
# renders inside a real page before routing to ../../design-accessibility/ for the audit.
```
