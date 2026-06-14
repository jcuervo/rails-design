# Gating accessibility (axe) in the visual-QA pipeline

This file is about making **axe part of the QA gate** — not how to set axe up. The axe
**setup, gem names, matchers, and the WCAG rules themselves** are canonical in
`../../design-accessibility/references/axe-system-tests.md` (and the rest of
`../../design-accessibility/SKILL.md`). Read that first; this reference only adds the
**gating angle**: driving the UI into each state before asserting, scoping to your
conformance target, combining axe with the system tests in
[system-tests-ui.md](system-tests-ui.md), and failing CI on a11y regressions.

## Quick Pattern

Reuse the **same JS-driven system test** that exercises the flow, then assert "zero axe
violations" **in each state** — the axe call is the one documented in
`../../design-accessibility/references/axe-system-tests.md`; here it's wired into the flow
as a gate. (Confirm the `axe-core-*` gem/matcher against that reference — names drift.)

**RSpec** — `spec/system/accessibility_gate_spec.rb`:

```ruby
require "rails_helper"

RSpec.describe "Accessibility gate", type: :system do
  it "stays accessible through the new-article modal flow" do
    visit articles_path
    expect(page).to be_axe_clean.according_to(:wcag22aa)     # initial state

    click_on "New article"
    expect(page).to have_selector("dialog[open]")             # settle, THEN assert
    expect(page).to be_axe_clean.within("dialog").according_to(:wcag22aa)

    click_on "Save"                                           # submit invalid → error state
    expect(page).to have_selector("[role='alert']")
    expect(page).to be_axe_clean.within("form").according_to(:wcag22aa)
  end
end
```

**Minitest** — `test/system/accessibility_gate_test.rb` (engine driven via
`axe-core-capybara`; the exact API is owned by the design-accessibility reference):

```ruby
require "application_system_test_case"
require "axe/capybara"

class AccessibilityGateTest < ApplicationSystemTestCase
  test "comment form is accessible after a failed submit" do
    visit article_path(articles(:published))
    click_on "Post"                                  # empty comment → validation error
    assert_selector "[role='alert']"                 # drive into the error state first

    audit = Axe::Core.new(page).run                  # confirm API in design-accessibility ref
    assert audit.passed?, audit.failure_message      # a violation fails the build
  end
end
```

## When to pick / not pick

- **axe assertions inside the flow tests** *(Recommended)* — the gate lives next to the
  UI assertions, so every critical journey is checked in *each state* and a regression
  fails CI. The default once you have system tests.
- **A single "scan the homepage" axe test** — better than nothing, but misses modal/error
  states where most ARIA bugs hide. Use it only as a stopgap.
- **None** — no automated a11y guardrail. Not advised; manual passes alone regress.

## Deep Dive

- **Drive the UI into each state, then assert.** axe only sees the **current DOM**. The
  gate's value is asserting after a modal opens, a menu expands, or a form fails
  validation — assert the post-condition first (`dialog[open]`, `[role='alert']`) so Turbo
  has settled, *then* run axe. Asserting on initial load only is the most common gap.
- **Scope to your conformance target.** Pin the ruleset to the menu's target
  (`:wcag22aa`) so the gate's bar matches the project's commitment, and use `within` to
  scope to the region you just changed (the open dialog, the invalid form) — both ratchets
  legacy pages in gradually and keeps failures local.
- **Combine, don't duplicate.** The axe call rides on the *same* system test that does the
  Turbo/Stimulus assertions from [system-tests-ui.md](system-tests-ui.md) — one test that
  proves the flow works **and** stays accessible. No separate a11y-only suite to maintain.
- **Fail CI on regressions.** A new violation should fail the build like any test, in the
  same CI job (`../../rails-testing/` owns the job). Triage a third-party widget's
  violation by excluding that **specific node/rule** with a ticket — never disable the
  check globally (see `../../design-accessibility/references/axe-system-tests.md`).
- **Automation is a floor, not a ceiling.** Green means "no *automatable* violations"
  (~30–50% of WCAG issues). Keyboard and screen-reader passes remain manual — owned by
  `../../design-accessibility/`.

## Common Pitfalls

- **Asserting only on initial load** → misses the modal/error/expanded states where ARIA
  bugs live. Drive into the state first.
- **Running before Turbo settles** → axe scans a half-rendered DOM. Wait on the
  post-condition, then assert.
- **Disabling a rule globally to go green** → hides real regressions. Exclude the specific
  node and file a ticket.
- **Re-documenting the axe setup here** → drift between this file and the canonical one.
  Link to `../../design-accessibility/references/axe-system-tests.md`; don't copy it.
- **Treating the green gate as "accessible"** → it's a floor. Keep the manual keyboard +
  SR passes from `../../design-accessibility/`.

## Verify

```bash
# The a11y gate runs as part of the system suite (detect framework):
bundle exec rspec spec/system 2>/dev/null || bin/rails test test/system
# Prove the gate bites: drop a <label> on the modal/comment form (or remove an alt),
# re-run → the axe assertion for that STATE must FAIL the build. A gate you haven't
# watched fail isn't gating anything.
```
