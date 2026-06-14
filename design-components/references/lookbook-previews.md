# Lookbook — preview components in isolation

Lookbook serves your ViewComponent/Phlex components in a browsable gallery, each rendered
in isolation with multiple states/params. The previews double as **living design-system
docs** and as the surface [`../../design-visual-qa/`](../../design-visual-qa/SKILL.md)
reviews against. It's the **Recommended** preview tool — add it as soon as you have more
than a few components.

## Quick Pattern

**Install** (Lookbook mounts a route; confirm the gem version + mount syntax against the
Lookbook docs for your release):

```bash
grep -E "lookbook" Gemfile.lock 2>/dev/null   # detect: already installed?
bundle add lookbook --group development        # typically development-only
```

**Mount the engine** behind a dev-only guard (verify the current mount API in the docs):

```ruby
# config/routes.rb
Rails.application.routes.draw do
  mount Lookbook::Engine, at: "/lookbook" if Rails.env.development?
end
```

**Write a preview** — one class per component, one method per state/variant:

```ruby
# test/components/previews/button_component_preview.rb
#   (or spec/components/previews/… on RSpec; Lookbook auto-discovers the preview path)
class ButtonComponentPreview < ViewComponent::Preview
  # @!group Variants
  def primary = render(ButtonComponent.new(label: "Save", variant: :primary))
  def ghost   = render(ButtonComponent.new(label: "Cancel", variant: :ghost))
  def danger  = render(ButtonComponent.new(label: "Delete", variant: :danger))
  # @!endgroup

  # Dynamic params render an interactive control panel in Lookbook:
  # @param label text
  # @param variant select [primary, ghost, danger]
  # @param size select [sm, md, lg]
  def playground(label: "Button", variant: :primary, size: :md)
    render(ButtonComponent.new(label:, variant: variant.to_sym, size: size.to_sym))
  end
end
```

**Browse:** boot the app and open `http://localhost:3000/lookbook` — every variant and the
interactive playground are listed in the sidebar.

## When to pick / not pick

- **Pick** once you have more than a few components — it's living documentation *and* the
  visual-QA review surface, so it pays for itself fast.
- **Pick** when reviewers/designers need to see every variant/state without hunting for a
  page that happens to render it.
- **Not** yet for a tiny library — preview in real pages and add Lookbook when the gallery
  would actually help (the "None" menu option).
- **Phlex previews work too** — Phlex components ([phlex.md](phlex.md)) preview the same
  way; confirm Phlex preview support against the Lookbook docs for your version.

## Deep Dive

- **One preview class per component, one method per state.** Each method is a named
  scenario (`primary`, `disabled`, `with_icon`) that renders the component with specific
  params — exactly the variants/sizes/states from
  [component-anatomy.md](component-anatomy.md), now browsable side-by-side.
- **Interactive params via `@param`.** Annotating `@param variant select [...]` gives
  Lookbook a live control panel so reviewers can flip variant/size/text without editing
  code — the fastest way to exercise the full matrix.
- **Previews are living docs.** They never go stale the way a screenshot in a wiki does —
  they render the *current* component. Treat the preview file as the component's
  documentation and keep a scenario for every meaningful state.
- **The visual-QA surface.** [`../../design-visual-qa/`](../../design-visual-qa/SKILL.md)
  drives visual-regression and `axe` checks against Lookbook previews because they isolate
  one component per URL — far more stable than asserting against a full app page. Author
  previews with that downstream use in mind.
- **Tokens flow through.** Previews render with your real CSS, so token edits
  ([`../../design-foundations/references/tokens-tailwind-config.md`](../../design-foundations/references/tokens-tailwind-config.md))
  and dark mode
  ([`../../design-foundations/references/dark-mode.md`](../../design-foundations/references/dark-mode.md))
  show up in the gallery — a quick way to eyeball that tokens reach components.
- **Keep it out of production.** Mount behind `Rails.env.development?` (or the test env for
  CI visual checks); don't expose the gallery publicly.
- **Discovery paths vary.** Lookbook looks for previews under a configured path
  (commonly `test/components/previews` or `spec/components/previews`). If previews don't
  appear, the path config is the first thing to check against the docs.

## Common Pitfalls

- **Mounted in production** → an open component gallery shipped to users. Guard with the
  env check.
- **Previews in the wrong directory** → Lookbook finds nothing; set/confirm the preview
  path in config.
- **One mega-method dumping every variant** → you lose the per-state isolation that makes
  previews reviewable. One method per scenario.
- **Letting previews rot** — a new variant with no preview is invisible to reviewers and
  visual QA. Add a scenario when you add a variant.
- **Assuming a route/gem detail** without checking — Lookbook's mount syntax, preview path,
  and `@param` controls have evolved across versions; verify against its docs.

## Verify

```bash
# Boot and confirm Lookbook serves the gallery and at least one preview:
bin/rails server -d && sleep 3
curl -fsS localhost:3000/lookbook -o /dev/null -w "lookbook=%{http_code}\n"
# A preview URL renders the component in isolation (adjust the path to your version's scheme):
curl -fsS "localhost:3000/lookbook/preview/button_component/primary" -o /tmp/pv.html 2>/dev/null \
  && grep -qE "btn|button" /tmp/pv.html && echo "✓ preview renders the component"
kill "$(cat tmp/pids/server.pid)"
# Eyeball the sidebar: every component lists its variants/states; the playground panel
# flips params live. This gallery is what ../../design-visual-qa/ reviews against.
```
