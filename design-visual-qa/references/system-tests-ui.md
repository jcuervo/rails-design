# System tests for Turbo/Stimulus UI flows

Capybara **system tests** that drive the real rendered UI — a Turbo Frame swap, a
Turbo Stream append, a modal open/close — and assert on what the user actually sees.
The **test stack** (framework, driver, fixtures, CI) is owned by `../../rails-testing/`;
this reference only adds the **UI-assertion layer** on top of it. **Detect the framework
first** (`spec/system` → RSpec, `test/system` → Minitest) and the driver
(`driven_by` in your system-test base class) before writing anything.

A **JS driver is required**: Turbo and Stimulus only run in a real browser. The Rails
default is **Selenium + headless Chrome**; **Cuprite** (CDP) is the no-Selenium-binaries
alternative. `rack_test` renders no JS — it can't swap a frame, process a stream, or
open a `<dialog>` — so these tests must run under the JS driver
(`../../rails-testing/` owns choosing and wiring it).

## Quick Pattern

The driver is already configured by `../../rails-testing/` — these snippets are the
**assertion layer**. Both use Capybara's **waiting matchers** (`have_*`, `have_no_*`),
which retry until `Capybara.default_max_wait_time`, so you never `sleep` for Turbo.

**Minitest** — `test/system/articles_test.rb`:

```ruby
require "application_system_test_case"

class ArticlesTest < ApplicationSystemTestCase
  test "editing an article swaps the Turbo Frame in place" do
    article = articles(:published)
    visit article_path(article)

    within "turbo-frame#article_#{article.id}" do
      click_on "Edit"
      fill_in "Title", with: "Updated title"
      click_on "Save"
    end

    # Waiting matcher: retries until the frame has re-rendered the show view.
    assert_selector "turbo-frame#article_#{article.id}", text: "Updated title"
    assert_no_selector "input[name='article[title]']"   # form is gone → swap settled
  end

  test "posting a comment appends one row via Turbo Stream" do
    visit article_path(articles(:published))

    assert_selector "#comments > .comment", count: 2
    fill_in "Comment", with: "Nice write-up"
    click_on "Post"

    # The append lands when the count goes to 3 — wait on the result, not a timer.
    assert_selector "#comments > .comment", count: 3
    assert_selector "#comments > .comment:last-child", text: "Nice write-up"
  end

  test "the new-article modal opens and closes" do
    visit articles_path
    click_on "New article"

    assert_selector "dialog[open] form"               # modal is open
    click_on "Cancel"
    assert_no_selector "dialog[open]"                 # closed → assertion waits for it
  end
end
```

**RSpec** — `spec/system/articles_spec.rb`:

```ruby
require "rails_helper"

RSpec.describe "Articles", type: :system do
  let(:article) { create(:article, :published) }

  it "swaps the Turbo Frame on edit" do
    visit article_path(article)

    within "turbo-frame#article_#{article.id}" do
      click_on "Edit"
      fill_in "Title", with: "Updated title"
      click_on "Save"
    end

    expect(page).to have_selector "turbo-frame#article_#{article.id}", text: "Updated title"
    expect(page).to have_no_field "article[title]"   # swap settled
  end

  it "appends a comment via Turbo Stream" do
    visit article_path(article)

    expect(page).to have_selector("#comments > .comment", count: 1)
    fill_in "Comment", with: "Nice write-up"
    click_on "Post"

    expect(page).to have_selector("#comments > .comment", count: 2)
    expect(page).to have_selector("#comments > .comment:last-child", text: "Nice write-up")
  end
end
```

## When to pick / not pick

- **System test for a UI flow** *(Recommended)* — anything that depends on Turbo/Stimulus
  rendering: frame swaps, stream updates, modals, inline edit, dropdowns. The only layer
  that proves the *rendered* behavior works end-to-end.
- **Request/controller test** — when you only need to assert the **response** (status,
  redirect, rendered HTML fragment) without JS. Faster; owned by `../../rails-testing/`.
  Use it for the bulk; reserve system tests for the few critical journeys.
- **Component/unit test** (ViewComponent/Phlex preview render) — for a single component's
  output in isolation, not a full flow. See `../../design-components/SKILL.md`.
- **`rack_test`** — never for Turbo/Stimulus. It runs no JS, so frames don't swap and
  streams don't apply. Only valid for static, no-JS pages.

## Deep Dive

- **Lean on the waiting matchers; never `sleep`.** `have_selector`, `have_text`,
  `have_no_selector`, `have_field`, `have_current_path` all retry until the timeout.
  Asserting the *post-condition* (the new text/count/closed dialog) is how you "wait for
  Turbo to settle" — Capybara blocks until it's true or fails. `sleep` is both slower and
  flakier.
- **Assert a frame swap by its result, not the request.** Scope with
  `within "turbo-frame#id"` and assert the new content is present **and** the old control
  (the form field, the "Edit" link) is gone. The disappearance is the proof the swap
  completed.
- **Assert a stream append by count.** `have_selector(sel, count: n)` waits for the row
  count to reach `n`. For prepend, assert `:first-child`; for append, `:last-child`;
  for replace/remove, assert the changed/absent node.
- **Modals: assert `dialog[open]`.** Native `<dialog>` exposes the `open` attribute —
  `assert_selector "dialog[open]"` to confirm open, `assert_no_selector "dialog[open]"`
  for closed. (The modal/overlay mechanics and a11y live in
  `../../design-interactions/SKILL.md`; this file only asserts the rendered state.)
- **`have_no_selector` ≠ `not have_selector`.** Use the negative matcher
  (`have_no_*` / `assert_no_selector`) so Capybara *waits for the element to disappear*.
  `expect(page).not_to have_selector` checks once and can pass before the swap removes it.
- **Use stable hooks.** Assert on `turbo-frame#id`, `dom_id`-based ids, or
  `data-testid`/`aria` attributes — not on Tailwind utility classes, which churn.
- **Driver, fixtures, CI are not yours.** `driven_by`, `Capybara.default_max_wait_time`,
  fixtures/factories, the CI job, and screenshot-on-failure config are all owned by
  `../../rails-testing/`. Confirm the JS-driver and Capybara version against that skill's
  setup rather than re-declaring it here.

## Common Pitfalls

- **Running under `rack_test`** → no Turbo/Stimulus; frames never swap. Ensure the test
  runs under the JS driver `../../rails-testing/` configured.
- **`sleep`-ing to "wait for Turbo"** → flaky and slow. Assert the post-condition with a
  waiting matcher instead.
- **`expect(...).not_to have_selector` for a closing modal/removed row** → checks once,
  passes before the swap. Use `have_no_selector` / `assert_no_selector` to wait it out.
- **Asserting before the stream lands** → assert on `count:` or the specific new node so
  Capybara blocks until the DOM updates.
- **Brittle selectors on utility classes** → a Tailwind tweak breaks the test. Target
  frame ids, `dom_id`, or `data-testid`.
- **Forgetting `within` on a frame** → a global `assert_selector` can match stale content
  elsewhere on the page. Scope to the frame you swapped.

## Verify

```bash
# The UI system suite runs green under the JS driver (detect framework):
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
# Failure screenshots (Capybara writes them here on a failed system test):
ls tmp/screenshots 2>/dev/null && echo "✓ screenshots dir present"
# Prove the assertion bites: change the saved title in the view (or break the stream
# target id) so the frame no longer shows "Updated title" → the swap assertion must FAIL.
# A UI test you haven't watched fail isn't guarding the flow.
```
