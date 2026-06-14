# Component anatomy — variants, sizes, states, slots

The design-system discipline that keeps a library from sprawling: express differences as
**parameters**, not forked components. This reference defines variants vs sizes vs states
vs slots, shows default + override **class merging**, and hand-rolls a primitive from raw
Tailwind utilities + tokens from [`../../design-foundations/`](../../design-foundations/SKILL.md)
— the architecture-agnostic core every component file leans on.

## Quick Pattern

**One component, four axes — none of them a fork.** A `class_names`-style merge lets call
sites extend without rewriting the component:

```ruby
# app/components/badge_component.rb
class BadgeComponent < ViewComponent::Base
  TONES = { neutral: "bg-zinc-100 text-zinc-700", success: "bg-green-100 text-green-800",
            warning: "bg-amber-100 text-amber-800", danger: "bg-red-100 text-red-800" }.freeze
  SIZES = { sm: "px-2 py-0.5 text-xs", md: "px-2.5 py-1 text-sm" }.freeze

  renders_one :icon   # slot: arbitrary content region

  def initialize(tone: :neutral, size: :md, disabled: false, class: nil, **attrs)
    @tone, @size, @disabled, @extra, @attrs = TONES.fetch(tone), SIZES.fetch(size),
                                              disabled, binding.local_variable_get(:class), attrs
  end

  # default classes + per-state classes + caller overrides, merged & deduped
  def classes
    class_names("inline-flex items-center gap-1 rounded-full font-medium",
                @tone, @size,
                "opacity-50 pointer-events-none" => @disabled,   # STATE
                @extra)                                          # caller OVERRIDE wins
  end
end
```

```erb
<%# app/components/badge_component.html.erb %>
<span class="<%= classes %>" <%= tag.attributes(@attrs) %>>
  <%= icon if icon? %><%= content %>
</span>
```

```erb
<%# call sites: differences are params, not different components %>
<%= render BadgeComponent.new(tone: :success) { "Active" } %>
<%= render BadgeComponent.new(tone: :danger, size: :sm, disabled: true) { "Archived" } %>
<%= render BadgeComponent.new(tone: :neutral, class: "ml-2") { "Draft" } %>   <%# override %>
```

Rails ships `class_names` (alias `token_list`) in `ActionView`; it accepts strings and
`"class" => condition` pairs and dedupes — use it instead of hand-joining strings.

## When to pick / not pick

- This **anatomy applies to every architecture** — ViewComponent
  ([viewcomponent.md](viewcomponent.md)), Phlex ([phlex.md](phlex.md), where `tokens(...)`
  is the equivalent merge), and even strict-locals partials
  ([erb-partials.md](erb-partials.md)).
- **Hand-roll the primitive** (raw utilities + tokens, below) when brand fidelity beats
  speed and no UI kit gets you exactly the look — otherwise wrap a kit
  ([ui-kit-daisyui.md](ui-kit-daisyui.md) / [ui-kit-flowbite.md](ui-kit-flowbite.md)).

## Deep Dive

The four axes — keep them distinct, because they have different shapes:

- **Variant** = *kind/intent* (primary/ghost/danger, neutral/success). A closed set →
  model as an enum keyed into a frozen hash; `fetch` to fail fast on a bad value.
- **Size** = *scale* (sm/md/lg). Also a closed set → a second hash. Variant and size are
  orthogonal: every variant works at every size, which is exactly why they're separate
  params, not a combinatorial `primary_small` explosion.
- **State** = *transient condition* (disabled, loading, selected, active, error). Driven by
  a boolean/value at render time, applied as conditional classes (`"…" => @disabled`) and
  the right ARIA — defer the ARIA itself to
  [`../../design-accessibility/references/aria-patterns.md`](../../design-accessibility/references/aria-patterns.md).
- **Slot** = *content region* (icon, header, footer, actions). Markup the caller provides,
  not config — `renders_one`/`renders_many` in ViewComponent, yielded blocks in Phlex. Use
  a slot for "stuff goes here", a param for "pick one of these".

Then the mechanics:

- **Variants over forks — the core rule.** Differences become parameters
  (`variant:`/`size:`/`disabled:`), never copy-pasted sibling components. One
  `ButtonComponent` with a `variant:` beats `PrimaryButtonComponent` +
  `GhostButtonComponent` + `DangerButtonComponent`; a change lands once.
- **Default + override class merging.** A component owns its base classes; the caller may
  pass `class:` to extend. Merge them (defaults first, caller last so it can win) through
  `class_names`/`token_list` (or Phlex's `tokens`). This is the single most important
  reuse mechanism — it lets a generic component absorb one-off spacing/layout tweaks
  without a new variant.
- **Closed sets `fetch`, open sets pass through.** Variant/size are closed → `fetch`
  (raises on typo). Arbitrary HTML attributes (`id`, `data-*`, `aria-*`) are open → collect
  with `**attrs` and splat via `tag.attributes` so callers can wire Hotwire/ARIA without
  the component enumerating every attribute.

### Hand-rolling a primitive from raw utilities + tokens

When no kit fits, build straight from Tailwind utilities bound to tokens — the component
*is* the abstraction, so call sites never see the raw utility soup:

```ruby
# app/components/button_component.rb — no UI kit, tokens from design-foundations
class ButtonComponent < ViewComponent::Base
  BASE = "inline-flex items-center justify-center font-medium rounded-card " \
         "transition focus-visible:outline-2 focus-visible:outline-offset-2 " \
         "disabled:opacity-50 disabled:pointer-events-none"
  VARIANTS = { primary: "bg-brand-600 text-white hover:bg-brand-700",   # token utilities
               ghost:   "bg-transparent text-brand-700 hover:bg-brand-50" }.freeze
  SIZES = { sm: "h-8 px-3 text-sm", md: "h-10 px-4", lg: "h-12 px-6 text-lg" }.freeze

  def initialize(variant: :primary, size: :md, **attrs)
    @variant, @size, @attrs = VARIANTS.fetch(variant), SIZES.fetch(size), attrs
  end
  def classes = class_names(BASE, @variant, @size)
end
```

`bg-brand-600`/`rounded-card` come from your `@theme` tokens
([`../../design-foundations/references/tokens-tailwind-config.md`](../../design-foundations/references/tokens-tailwind-config.md)),
so re-theming the button is a token edit, not a component edit. The focus-visible styles
satisfy [`../../design-accessibility/`](../../design-accessibility/SKILL.md) at the source.

## Common Pitfalls

- **A component per variant** → the sprawl this whole discipline exists to prevent. One
  component, `variant:` param.
- **Combining variant × size into one enum** (`primary_lg`) → combinatorial blowup. Keep
  the axes orthogonal.
- **Not accepting/merging the caller's `class:`** → every minor tweak forces a new variant.
- **Conditional classes left without matching ARIA** — a `disabled` state needs `disabled`/
  `aria-disabled` too; route the semantics to
  [`../../design-accessibility/references/aria-patterns.md`](../../design-accessibility/references/aria-patterns.md).
- **Hardcoding hex/palette utilities** instead of token utilities → unreachable by theming
  and dark mode.
- **A slot used where a param belongs** (or vice-versa) — config is a param; arbitrary
  markup is a slot.

## Verify

```bash
# Unit test asserts variant, size, state, and caller-override merge all resolve correctly:
cat > test/components/badge_component_test.rb <<'RUBY'
require "test_helper"
class BadgeComponentTest < ViewComponent::TestCase
  def test_variant_and_size
    render_inline(BadgeComponent.new(tone: :success, size: :sm)) { "Active" }
    assert_selector "span.bg-green-100.text-xs", text: "Active"
  end
  def test_state_and_caller_override_merge
    render_inline(BadgeComponent.new(tone: :neutral, disabled: true, class: "ml-2")) { "Draft" }
    assert_selector "span.opacity-50.ml-2"
  end
  def test_unknown_variant_raises
    assert_raises(KeyError) { BadgeComponent.new(tone: :bogus) }
  end
end
RUBY
bin/rails test test/components 2>/dev/null || bundle exec rspec spec/components
# Then browse every variant/size/state side-by-side in Lookbook (lookbook-previews.md).
```
