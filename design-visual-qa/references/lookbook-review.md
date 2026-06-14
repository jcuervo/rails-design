# Lookbook as the manual visual-review surface

**Lookbook** renders every component and every component *state* in isolation, in one
browsable gallery — the manual visual-review surface for QA. The Lookbook **setup**
(gem, mount route, writing previews) is owned by
`../../design-components/references/lookbook-previews.md`; read it first. This reference
adds the **QA angle**: using Lookbook to review every state in one place, and
**screenshotting previews** for visual regression (tying back to
[visual-regression.md](visual-regression.md)). **Detect first**: check `Gemfile.lock` for
`lookbook` and confirm the mount path in `config/routes.rb` — the gem's routes/preview API
drift, so confirm against the installed version's docs.

## Quick Pattern

A preview enumerates a component's states (the setup for this lives in
`../../design-components/references/lookbook-previews.md`); for QA you **review them** at
the Lookbook URL and **screenshot each** for regression. Each preview/scenario renders at
its own URL, which is exactly what a screenshot test visits:

```ruby
# test/system/lookbook_visual_test.rb — screenshot Lookbook previews for regression
require "application_system_test_case"

class LookbookVisualTest < ApplicationSystemTestCase
  setup { page.driver.browser.manage.window.resize_to(1280, 800) }   # pin viewport

  # Each component state has a stable preview URL — confirm the path shape against
  # the installed Lookbook version (../../design-components/references/lookbook-previews.md).
  PREVIEWS = {
    "button_default"  => "/lookbook/preview/button_component/default",
    "button_disabled" => "/lookbook/preview/button_component/disabled",
    "badge_states"    => "/lookbook/preview/badge_component/all_states",
  }.freeze

  PREVIEWS.each do |name, path|
    test "#{name} preview matches baseline" do
      visit path
      assert_selector "body"                                   # settle the render
      page.save_screenshot(Rails.root.join("tmp/screenshots/lookbook/#{name}.png"))
    end
  end
end
```

Diff `tmp/screenshots/lookbook/*.png` against committed baselines and gate CI exactly as
in [visual-regression.md](visual-regression.md) — isolating components keeps each diff
tiny and the failure obvious (one component, one state).

## When to pick / not pick

- **Lookbook as the review surface** *(Recommended when a component library exists)* —
  every component and state in one gallery: hover/disabled/loading/empty/error, light and
  dark, responsive widths. The fastest way to eyeball a design system and the cleanest
  source for component-level screenshot baselines.
- **Screenshot full pages instead** — when the risk is **layout/composition** (how
  components sit together on a real page), not a single component. Use page shots from
  [visual-regression.md](visual-regression.md); they're complementary, not exclusive.
- **No Lookbook** — small libraries reviewed in real pages only. Acceptable; you lose the
  one-place state gallery and the tidy per-component baselines. (Setup trade-off lives in
  `../../design-components/SKILL.md`.)

## Deep Dive

- **Review every state, in one place.** The point of Lookbook for QA is coverage: a
  preview that enumerates *all* of a component's states surfaces the ones real pages rarely
  hit (long-text overflow, empty, error, disabled, loading). Scan them together to catch
  inconsistency a page-by-page review misses.
- **Stable preview URLs are screenshot targets.** Each preview/scenario renders at its own
  route, so the visual-regression loop just `visit`s it. Isolated components give **small,
  legible diffs** — a failure points at one component+state, not a noisy full page.
- **Pin viewport + disable animation here too.** Same determinism rules as
  [visual-regression.md](visual-regression.md): fixed window size, fonts loaded,
  transitions off. Review (and baseline) at multiple widths if the component is responsive.
- **Dark mode in the gallery.** Review components under both themes — Lookbook can host a
  light/dark toggle so a single pass catches `dark:` regressions across the set (theme
  mechanics: `../../design-foundations/`).
- **Lookbook is manual review + a baseline source, not the gate itself.** It's where a
  human looks and where screenshots come from; the **gate** is the diff in CI
  ([visual-regression.md](visual-regression.md)) and the a11y assertions
  ([accessibility-tests.md](accessibility-tests.md)). You can also point axe at a preview
  URL to check a component's a11y in isolation.
- **Don't ship the preview mount to untrusted prod.** Lookbook exposes your component
  internals; mount it in non-production or behind auth. The mount/route config is owned by
  `../../design-components/references/lookbook-previews.md` — confirm it there.

## Common Pitfalls

- **Re-documenting Lookbook setup here** → drift. The gem, mount route, and preview API
  are owned by `../../design-components/references/lookbook-previews.md`; link, don't copy.
- **Previews that only show the happy state** → the gallery hides nothing useful. Enumerate
  empty/error/disabled/loading too.
- **Hard-coding preview URLs that the gem version doesn't match** → 404s. Confirm the route
  shape against the installed Lookbook version.
- **Screenshotting previews without pinning viewport/fonts/animation** → flaky diffs. Apply
  the same determinism rules as [visual-regression.md](visual-regression.md).
- **Mounting Lookbook in production unprotected** → leaks component internals. Restrict it.

## Verify

```bash
# Lookbook is mounted and serving previews (detect the gem + path first):
grep -q "lookbook" Gemfile.lock && echo "✓ lookbook installed"
bin/rails routes 2>/dev/null | grep -i lookbook    # confirm the mount path
# Screenshot the previews and confirm they captured (detect framework):
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
ls tmp/screenshots/lookbook 2>/dev/null && echo "✓ preview screenshots captured"
# Prove the review surface bites: change a component's padding/color, re-render its
# preview, and diff against the committed baseline → the per-component diff must FAIL.
```
