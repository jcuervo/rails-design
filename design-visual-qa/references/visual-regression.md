# Visual regression — screenshot baselines + diffing

Catch **unintended visual changes** by screenshotting key pages/components and diffing
against a committed **baseline**. The screenshots come from the same Capybara system
tests in [system-tests-ui.md](system-tests-ui.md); the **test stack** (driver, CI) is
owned by `../../rails-testing/`. This reference adds the **capture + diff + flake-taming**
layer. **Detect first**: a JS driver is required (Selenium/Cuprite, owned by
`../../rails-testing/`), and check `Gemfile.lock` for `capybara-screenshot` / `percy` /
`chromatic` before choosing a tool — gem names and APIs drift, so confirm against the
installed version's docs.

## Quick Pattern

**Built-in capture (Recommended starting point)** — every Capybara driver has
`save_screenshot`; drive the UI into the state, settle Turbo, then capture. Pin the
viewport and disable animation so the image is deterministic.

**Minitest** — `test/system/visual_test.rb`:

```ruby
require "application_system_test_case"

class VisualTest < ApplicationSystemTestCase
  setup do
    page.driver.browser.manage.window.resize_to(1280, 800)   # pin viewport (Selenium)
  end

  test "dashboard matches its baseline" do
    visit dashboard_path
    assert_selector "[data-testid='dashboard-loaded']"        # wait for Turbo to settle first

    # Mask dynamic regions so timestamps/avatars don't create false diffs:
    page.execute_script(<<~JS)
      document.querySelectorAll('[data-visual-mask]').forEach(el => el.style.visibility = 'hidden')
    JS

    page.save_screenshot(Rails.root.join("tmp/screenshots/dashboard.png"))
  end
end
```

Diff `tmp/screenshots/dashboard.png` against the committed baseline
(`doc/visual/baseline/dashboard.png`) in CI with an image-compare step; **fail the job on
diff**, and on an *approved* change, copy the new screenshot over the baseline and commit.

**capybara-screenshot approach (in-repo, free)** — when the `capybara-screenshot` gem is
installed it auto-captures on failure and gives helpers to standardize naming/location.
Confirm the helper API against the gem's README — it varies by version. The baseline
strategy (commit images, diff, gate) is the same.

**Percy / Chromatic (hosted, paid)** — replace the local diff with a SaaS upload:

```ruby
# Gemfile (:test): gem "percy-capybara"   # confirm the current gem + API in Percy's docs
# test/system/visual_test.rb
require "percy/capybara"

test "dashboard snapshot (Percy)" do
  visit dashboard_path
  assert_selector "[data-testid='dashboard-loaded']"
  Percy.snapshot(page, name: "Dashboard")   # uploaded; diffed + reviewed in Percy's UI
end
```

## When to pick / not pick

- **Built-in screenshot diffing** *(Recommended)* — `save_screenshot` + a committed
  baseline + a CI image-compare step. Free, in-repo, zero external dependency; **you own
  the flakiness**. The default for most apps. Pair with `capybara-screenshot` for capture
  ergonomics if installed.
- **Percy / Chromatic (SaaS)** — hosted diffing with a **review UI**, baseline branching,
  and cross-browser/responsive matrices. Pick it when you need designer-facing review of
  diffs and will pay + accept an external dependency. Chromatic pairs naturally with a
  component gallery; Percy is framework-agnostic.
- **None** — rely on system-test assertions + manual review. Lightest; acceptable for
  small apps, but **misses silent visual drift** (a spacing/color regression that breaks
  no assertion). Choose it deliberately and say so.

## Deep Dive

- **Determinism is everything.** A visual baseline is only useful if the same input
  produces the same pixels. Pin the **viewport size**, ensure **fonts are loaded** (wait
  for a known glyph or use a web-font-ready hook; system-font fallback shifts metrics),
  and **disable animations/transitions** (inject `* { transition: none !important;
  animation: none !important; }` or set `prefers-reduced-motion`).
- **Settle Turbo before you shoot.** Capture *after* the frame swap / stream / modal has
  rendered — assert the post-condition first (same waiting matchers as
  [system-tests-ui.md](system-tests-ui.md)) so you never screenshot a half-rendered DOM.
- **Mask dynamic regions.** Timestamps, relative times ("3 min ago"), avatars, random
  ids, and seeded content cause false diffs. Hide or neutralize them — tag nodes with a
  `data-visual-mask` hook and hide them before capture, or use the SaaS tool's
  region-masking feature.
- **Where baselines live.** Commit approved baselines to the repo (e.g.
  `doc/visual/baseline/`) so a diff is reviewable in the PR. Keep *generated* screenshots
  in `tmp/screenshots/` and gitignore them. SaaS tools store baselines server-side, keyed
  to a base branch instead.
- **How diffs gate CI.** The job captures, diffs against baseline, and **fails on any
  diff over threshold**, uploading the diff image as an artifact. Updating a baseline is a
  deliberate, reviewed commit — never an automatic overwrite. The CI wiring itself is
  owned by `../../rails-testing/`.
- **Component vs page shots.** Screenshot whole pages for layout regressions and isolated
  **components** (Lookbook previews) for component-level ones —
  [lookbook-review.md](lookbook-review.md) covers screenshotting previews.
- **Headless vs headed render differences.** Anti-aliasing and font rendering differ
  across OSes; generate baselines in the **same environment as CI** (often a container) or
  diffs will be noisy. Cuprite and Selenium can also render subtly differently — keep one
  driver for visual baselines.

## Common Pitfalls

- **Unpinned viewport / fonts** → every run differs. Pin window size and wait for fonts
  before capture.
- **Animations mid-flight** → non-deterministic pixels. Disable transitions/animations
  globally in the test environment.
- **Capturing before Turbo settles** → half-rendered screenshots. Assert the
  post-condition first.
- **Not masking timestamps/dynamic data** → perpetual false diffs; the team learns to
  ignore failures (the guardrail rots). Mask them.
- **Baselines generated on a dev Mac, diffed in Linux CI** → constant noise. Generate
  baselines in the CI environment.
- **Auto-overwriting the baseline on diff** → regressions get blessed silently. Baseline
  updates must be a reviewed commit.
- **Asserting a gem name/API from memory** → `capybara-screenshot`/Percy/Chromatic APIs
  drift. Confirm against the installed version's docs.

## Verify

```bash
# Run the visual suite; it captures into tmp/screenshots (detect framework):
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
ls tmp/screenshots 2>/dev/null && echo "✓ screenshots captured"
# Prove the diff bites: nudge a layout (change a padding/color on the captured page),
# re-run, and diff the new tmp/screenshots/*.png against doc/visual/baseline/*.png —
# the CI diff step must FAIL. A baseline you've never watched flag a change isn't guarding.
```
