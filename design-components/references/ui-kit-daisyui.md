# daisyUI — semantic component classes, wrapped

daisyUI adds semantic component classes on top of Tailwind (`btn`, `btn-primary`,
`card`, `badge`, `alert`) plus a theme system — the least markup of any kit, themeable,
no JS bloat. The discipline: **wrap its classes inside your own components** so call
sites stay semantic and the kit stays swappable, and let its themes ride on the tokens
[`../../design-foundations/`](../../design-foundations/SKILL.md) established.

## Quick Pattern

> **Version note (verify before installing):** daisyUI **5** targets **Tailwind v4** and
> installs as a **CSS plugin** (`@plugin "daisyui";`) — not a JS-config plugin. daisyUI
> **6** is expected in 2026. Detect the installed daisyUI major and your Tailwind major,
> and confirm the install against the daisyUI docs for your version before running
> anything below.

**Detect first:**

```bash
grep -E "daisyui" package.json package-lock.json yarn.lock 2>/dev/null   # installed? which major?
grep -rE "@plugin\s+\"daisyui\"|require\(.daisyui.\)" app/assets/tailwind tailwind.config.js 2>/dev/null
```

**Install (daisyUI 5 / Tailwind v4 — CSS plugin).** Add the npm dep, then register it in
the CSS entrypoint:

```bash
npm install -D daisyui   # confirm flags/version against daisyUI docs
```

```css
/* app/assets/tailwind/application.css */
@import "tailwindcss";
@plugin "daisyui";                 /* daisyUI 5 registers via CSS @plugin */
@plugin "daisyui/theme" {          /* optional: tune a theme inline */
  name: "light";
  default: true;
}
```

For a **Tailwind v3 / older-daisyUI** app you'd instead add `require("daisyui")` to
`plugins` in `tailwind.config.js` — detect the major and follow that version's docs.

**Wrap the kit class in a component** so call sites never type `btn-primary` directly:

```ruby
# app/components/button_component.rb — same shape as viewcomponent.md, daisyUI classes inside
class ButtonComponent < ViewComponent::Base
  VARIANTS = { primary: "btn-primary", ghost: "btn-ghost", danger: "btn-error" }.freeze
  def initialize(label:, variant: :primary) = (@label, @variant = label, VARIANTS.fetch(variant))
  def classes = "btn #{@variant}"
end
```

```erb
<%# the call site stays semantic — no daisyUI class names leak out %>
<%= render ButtonComponent.new(label: "Save", variant: :primary) %>
```

## When to pick / not pick

- **Pick** when you want maximum-velocity components with the least markup and built-in
  theming/dark mode — it's the **Recommended** UI kit.
- **Pick** when daisyUI's `data-theme` system is how you want to do theming/dark mode
  (see [`../../design-foundations/references/dark-mode.md`](../../design-foundations/references/dark-mode.md)
  and [`theming-daisyui.md`](../../design-foundations/references/theming-daisyui.md)).
- **Not** when you need pixel-exact brand fidelity beyond what themes allow → hand-rolled
  ([component-anatomy.md](component-anatomy.md)).
- **Not** when you need a big catalog of *interactive* prebuilt components → Flowbite
  ([ui-kit-flowbite.md](ui-kit-flowbite.md)). daisyUI is CSS-only; interactivity is yours
  (Stimulus/Turbo, owned by [`../../rails-hotwire/SKILL.md`](../../rails-hotwire/SKILL.md)).

## Deep Dive

- **CSS-only, no JS.** daisyUI ships *classes*, not behavior — `btn` styles a button but
  the open/close of a `modal`, the dropdown toggle, etc. are your Hotwire concern. That's
  a feature: no kit JS to collide with Turbo/Stimulus.
- **Themes ride on tokens.** daisyUI themes are sets of semantic CSS variables
  (`--color-primary`, `--color-base-100`). Point them at your brand tokens so daisyUI and
  your hand-rolled components share one palette — theming details in
  [`../../design-foundations/references/theming-daisyui.md`](../../design-foundations/references/theming-daisyui.md).
- **Wrap, don't sprinkle.** Typing `btn btn-primary` across hundreds of views couples
  every call site to daisyUI. Wrapping it in `ButtonComponent` means switching kits (or
  daisyUI majors, where class names can change) is a handful of component edits, not a
  repo-wide find-replace.
- **Semantic class names are the API.** `btn-primary`/`alert-error`/`badge-success` map to
  theme colors, so a theme swap re-skins everything for free — keep using the semantic
  variants, not raw color utilities, inside the wrapper.
- **Mix with raw Tailwind freely.** daisyUI classes compose with utilities
  (`btn btn-primary w-full gap-2`); use tokens
  ([`../../design-foundations/references/tokens-tailwind-config.md`](../../design-foundations/references/tokens-tailwind-config.md))
  for spacing/layout around the component.
- **Major-version drift is real.** Class names, theme syntax, and the install model have
  changed across daisyUI majors (the JS-plugin → CSS-`@plugin` move is one example). Keep
  every version-specific fact behind the detect step above and the docs link.

## Common Pitfalls

- **Assuming the wrong install model** — adding `require("daisyui")` to a JS config on a
  Tailwind v4 app (which has no JS config) does nothing; v4 + daisyUI 5 uses `@plugin`.
  Detect the major.
- **Leaking `btn-primary` into every view** instead of wrapping it → painful kit/version
  migrations later.
- **Expecting interactivity** — daisyUI's `modal`/`dropdown`/`collapse` are CSS-styled
  shells; wire behavior with Hotwire ([`../../design-interactions/SKILL.md`](../../design-interactions/SKILL.md)
  for the visual shape, [`../../rails-hotwire/SKILL.md`](../../rails-hotwire/SKILL.md) for
  the plumbing).
- **Theme palette diverging from brand tokens** → daisyUI components and hand-rolled ones
  look like two design systems. Bind themes to tokens.
- **Skipping a CSS rebuild** — class/theme edits don't show until `tailwindcss:build` /
  `assets:precompile` runs.

## Verify

```bash
# Build CSS and confirm daisyUI component classes actually compiled (not just referenced):
bin/rails tailwindcss:build 2>/dev/null || bin/rails assets:precompile
grep -rqE "\.btn|\.card|\.badge|\.alert" app/assets/builds public/assets 2>/dev/null \
  && echo "✓ daisyUI classes compiled"
# Component unit test asserts the wrapper emits the daisyUI class:
bin/rails test test/components 2>/dev/null || bundle exec rspec spec/components
# Boot + eyeball a themed component in a page (swap data-theme to confirm theming rides tokens):
bin/rails server -d && sleep 3
curl -fsS localhost:3000/ -o /tmp/p.html && grep -qE "btn|card|badge|alert" /tmp/p.html && echo "✓ renders in page"
kill "$(cat tmp/pids/server.pid)"
```
