# Phlex — components as pure Ruby

Phlex builds components as plain Ruby objects with a `view_template` method — no ERB
sidecar, no template files. Markup is method calls, so composition, refactoring, and
type-checking are ordinary Ruby. It's the pick when the team wants Ruby-all-the-way and
maximum composability; it's a bigger shift from ERB than ViewComponent. The base
view-layer pick is owned by [`../../rails-hotwire/SKILL.md`](../../rails-hotwire/SKILL.md).

## Quick Pattern

**Install** (confirm the gem name/version against the phlex-rails docs for your release):

```bash
bundle add phlex-rails
bin/rails generate phlex:component Button   # generator availability varies by version
```

**Component** — markup is Ruby; variants/sizes are constructor params:

```ruby
# app/components/button.rb
class Components::Button < Phlex::HTML
  VARIANTS = { primary: "btn-primary", ghost: "btn-ghost", danger: "btn-error" }.freeze
  SIZES    = { sm: "btn-sm", md: "", lg: "btn-lg" }.freeze

  def initialize(label: nil, variant: :primary, size: :md, **attrs)
    @label   = label
    @variant = VARIANTS.fetch(variant)
    @size    = SIZES.fetch(size)
    @attrs   = attrs
  end

  def view_template(&block)
    button(class: tokens("btn", @variant, @size), **@attrs) do
      @label ? plain(@label) : yield_content(&block)
    end
  end
end
```

**Render it** from a view or straight from a controller:

```erb
<%# in an ERB view %>
<%= render Components::Button.new(label: "Save", variant: :primary) %>
```

```ruby
# in a controller — Phlex components render without a template file
def show
  render Components::Button.new(label: "Save")
end
```

## When to pick / not pick

- **Pick** when the team prefers Ruby over templates — composition, conditionals, and
  extraction are just methods and objects, and editors/type tools understand them.
- **Pick** for deeply composed UIs where passing blocks between Ruby components beats
  threading `yield`/partials through ERB.
- **Not** if the team is ERB-fluent and wants designers editing markup → ViewComponent's
  sidecar template is friendlier ([viewcomponent.md](viewcomponent.md)).
- **Not** for a few static snippets → [erb-partials.md](erb-partials.md).
- **Don't** run Phlex *and* ViewComponent for the same library — detect what's installed
  ([`../SKILL.md`](../SKILL.md) Detect step) and match it.

## Deep Dive

- **`view_template` is the render body.** Every HTML element is a method (`button`,
  `div`, `span`); attributes are keyword args; nested blocks build children. No string
  templates means no template lookup and no ERB escaping surprises.
- **`tokens(...)` for class merging.** Phlex ships a `tokens` helper that joins/dedupes
  class fragments and supports conditional tokens — use it instead of string
  concatenation. It's the Phlex-native version of the `class_names` merge in
  [component-anatomy.md](component-anatomy.md).
- **Composition is object composition.** Render one component inside another with
  `render Components::Card.new { ... }`; pass blocks for slot-like content. No
  `renders_one`/`renders_many` DSL — it's just Ruby yielding.
- **Wrap UI-kit classes inside the component.** daisyUI's `btn btn-primary`
  ([ui-kit-daisyui.md](ui-kit-daisyui.md)) lives in the Ruby, not the call site, so the
  kit stays swappable.
- **Tokens via Tailwind utilities.** Reference token-generated classes from
  [`../../design-foundations/references/tokens-tailwind-config.md`](../../design-foundations/references/tokens-tailwind-config.md)
  as strings passed to `class:`.
- **Lookbook previews work** for Phlex too — generate one per component so each
  variant/state is browsable ([lookbook-previews.md](lookbook-previews.md)).
- **Trade-off vs ViewComponent.** Phlex: no template files, faster render in
  microbenchmarks, pure-Ruby refactors. ViewComponent: ERB sidecar designers can edit,
  larger community, the `renders_one/many` slot DSL. Both unit-test and preview in
  isolation; the choice is template-vs-Ruby ergonomics, not capability.

## Common Pitfalls

- **Manual string class joins** (`"btn #{variant}"`) instead of `tokens(...)` → missed
  dedupe and awkward conditionals.
- **Helper access assumptions.** Rails view helpers/route helpers are available through
  phlex-rails but the surface differs from ERB — check the gem's docs rather than
  assuming a helper is in scope.
- **Mixing architectures** — adding Phlex to a ViewComponent app (or vice-versa) splits
  the library. Pick one per project.
- **Putting behavior in the component** — Turbo/Stimulus wiring belongs to
  [`../../rails-hotwire/SKILL.md`](../../rails-hotwire/SKILL.md); the component emits
  markup + `data-` attributes only.

## Verify

```bash
# Unit test renders a Phlex component in isolation (phlex-rails ships test helpers;
# confirm the exact helper/assertion API against your gem version):
cat > test/components/button_test.rb <<'RUBY'
require "test_helper"
class Components::ButtonTest < ActiveSupport::TestCase
  include Phlex::Testing::Rails::ViewHelper

  def test_renders_primary
    output = render Components::Button.new(label: "Save", variant: :primary)
    assert_includes output, "btn-primary"
    assert_includes output, "Save"
  end
end
RUBY
bin/rails test test/components 2>/dev/null || bundle exec rspec spec/components
# Then preview every variant in Lookbook (lookbook-previews.md) and confirm it renders
# in a real page before the ../../design-accessibility/ audit.
```
