# Automated a11y testing — axe-core in system tests

The recommended automation: run the **axe-core** engine against real rendered pages
inside your Capybara **system tests**, so a11y regressions fail CI. Axe catches roughly
**30–50%** of WCAG issues automatically (missing names/labels, invalid ARIA, color
contrast, structure) — the deterministic ones. It can't judge focus order, meaningful
names, or sensible announcements, so it complements but never replaces the manual
keyboard + screen-reader passes ([keyboard-navigation.md](keyboard-navigation.md),
[screen-reader-testing.md](screen-reader-testing.md)).

The **test stack** (driver, framework, CI) is owned by `../../rails-testing/`; this
reference only adds the a11y assertion on top of it. **Detect the framework first**
(`spec/` → RSpec, `test/` → Minitest) and verify the current gem names/API against the
dequelabs `axe-core-gems` docs — they drift.

## Quick Pattern

**RSpec** — the `axe-core-rspec` matcher (uses a JS-capable driver):

```ruby
# Gemfile (:test): gem "axe-core-rspec"
# spec/system/dashboard_spec.rb
require "rails_helper"
RSpec.describe "Dashboard", type: :system do
  it "is accessible" do
    visit dashboard_path
    expect(page).to be_axe_clean          # whole page, default WCAG rules
    # scope / filter when iterating on legacy pages:
    # expect(page).to be_axe_clean.within("#main").according_to(:wcag22aa)
  end
end
```

**Minitest** — there's no official Minitest matcher; drive the engine via
`axe-core-capybara` / `axe-core-api` and assert on the result:

```ruby
# Gemfile (:test): gem "axe-core-capybara"
# test/system/dashboard_test.rb
require "application_system_test_case"
require "axe/capybara"
class DashboardTest < ApplicationSystemTestCase
  test "dashboard is accessible" do
    visit dashboard_url
    audit = Axe::Core.new(page).run   # API shape varies by version — confirm in the gem docs
    assert audit.passed?, audit.failure_message
  end
end
```

> The exact Minitest helper/API differs by version. Confirm against the installed
> `axe-core-*` gem's README rather than copying verbatim; the principle (run axe on the
> visited page, assert zero violations) is stable.

## When to pick / not pick

- **axe-core in system tests** *(Recommended)* — enforced in CI, scoped to real pages,
  asserts on specific rule sets. The default for a Rails app that already has system tests.
- **Manual axe DevTools** (browser extension) — fast spot checks while building; great for
  triage, **not** enforced. Use alongside, not instead of, the CI assertion.
- **Lighthouse CI** — gives a page-level a11y *score* in CI next to performance; coarser
  than per-rule axe assertions and noisier. Pick it if you already run Lighthouse CI for
  perf and want a11y trend lines too.
- **Not** a replacement for manual testing — automation can't find ~half of issues.

## Deep Dive

- **Requires a JS driver.** axe runs in the browser, so the test needs a JS-capable
  Capybara driver (Selenium/headless Chrome or Cuprite — owned by `../../rails-testing/`).
  `rack_test` can't run axe.
- **Scope and rule sets.** Run on the whole page by default; scope with `.within("#main")`
  to ratchet legacy pages in gradually. Target a ruleset (`:wcag2aa`, `:wcag22aa`) so the
  bar matches your conformance target (the menu).
- **Triage, don't blanket-skip.** When a third-party widget trips a rule, exclude that
  specific node/rule with a comment and a ticket — never disable the whole check.
- **Cover states, not just initial load.** Assert after opening a modal, expanding a menu,
  submitting an invalid form — that's where ARIA-state and focus bugs live. axe only sees
  the current DOM, so drive the UI into each state first.
- **CI gate.** Put the a11y system tests in the same CI job as the rest of the suite
  (`../../rails-testing/`); a violation should fail the build like any test.
- **Contrast caveat.** axe's color-contrast rule needs the real rendered colors — run
  against the built CSS, and it can miss text over images/gradients (check those manually,
  [color-contrast.md](color-contrast.md)).

## Common Pitfalls

- **Using `rack_test`** → axe can't run (no JS). Tag these tests to the JS driver.
- **Only testing the initial page** → misses modal/dropdown/error states where most ARIA
  bugs are. Drive the interaction first, then assert.
- **Disabling a rule globally** to get green → hides real issues. Exclude the specific node.
- **Treating green as "accessible"** → it means "no *automatable* violations." Keyboard +
  SR passes are still required.
- **Asserting before Turbo settles** → run after the frame/stream finishes (wait for the
  expected content) or axe scans a half-rendered DOM.

## Verify

```bash
# The a11y assertions run and pass as part of the system suite:
bundle exec rspec spec/system 2>/dev/null || bin/rails test test/system
# A deliberately broken page (remove an <img alt>, drop a label) should now FAIL the
# axe assertion — prove the check actually bites before trusting a green run.
```
