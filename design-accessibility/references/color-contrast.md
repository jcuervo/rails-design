# Color contrast (audit)

The audit-side companion to `../../design-foundations/references/color-and-contrast.md`
(which sets safe tokens at the source). Here you *measure* the rendered result against
WCAG 2.2 AA and catch the cases tokens alone miss — state colors, overlays, disabled
text, charts, and dark mode.

## Quick Pattern

Assert contrast automatically with axe (it has a dedicated `color-contrast` rule):

```ruby
# system test — fail on any contrast violation on the page
test "dashboard meets contrast" do
  visit dashboard_path
  assert_axe_clean   # see axe-system-tests.md; or scope to the color-contrast rule
end
```

Manual spot check: browser devtools → inspect element → the color picker shows the
contrast ratio and a pass/fail for AA.

## AA ratios (the targets)

- **Normal text:** ≥ **4.5:1**.
- **Large text** (≥ 24px regular, or ≥ 18.66px / 14pt **bold**): ≥ **3:1**.
- **UI components & graphical objects** (input borders, icons, focus indicators, chart
  lines, toggle states): ≥ **3:1** against adjacent colors (1.4.11).
- **AAA** (if a criterion demands it): 7:1 normal / 4.5:1 large.
- **Exempt:** disabled controls, pure decoration, logos.

## When to pick / not pick

- **Audit every theme.** A pair that passes on white can fail on `zinc-900` — check light
  **and** dark.
- **Audit states, not just defaults** — hover, focus, active, selected, error, disabled-adjacent.
- **Don't** fix contrast inline per element — push the fix back to the token
  (`../../design-foundations/`) so it propagates everywhere.

## Deep Dive — where contrast actually fails

- **Muted/secondary/placeholder text.** The #1 violation: light gray helper text under
  4.5:1. Find the lightest gray that passes on every surface it appears on.
- **Brand color as text/background.** Mid-light brand colors fail with white text *and*
  with dark text — that's why semantic UIs pair `brand` with a tuned `on-brand`. Don't
  use `text-brand` for body copy on light surfaces.
- **State colors.** `success`/`warning`/`error` text and their backgrounds must each pass;
  a pale yellow "warning" pill with white text almost never does.
- **Focus rings & input borders** are UI components → 3:1. A pretty-but-pale ring fails.
- **Text over images/gradients** (heroes): no fixed pair — add a scrim/overlay and verify
  against the *lightest* area the text crosses.
- **Charts/data viz.** Series colors must differ by 3:1 from each other and the background,
  and not rely on hue alone — add labels/patterns (1.4.1).
- **Don't rely on color alone (1.4.1).** Errors, required fields, status, links-in-text:
  add an icon, underline, or text label so meaning survives color blindness/grayscale.

## Common Pitfalls

- **Passing in light, failing in dark** (or vice-versa) → always test both palettes.
- **Placeholder as label** → low contrast and a usability problem; use real labels
  (`../../design-forms/`).
- **Opacity on text** (`text-zinc-900/60`) silently drops the effective ratio below AA.
- **Anti-aliased thin icons/borders** that technically pass but read faint — give UI
  elements margin above 3:1.
- **Status by hue only** (red/green badges) → invisible to many users.

## Verify

```bash
# Automated — axe color-contrast rule across key pages, in CI:
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
# Manual:
#  - devtools color picker on body text, muted text, buttons, badges, borders → ≥ targets
#  - toggle dark mode and re-check the same elements
#  - grayscale the page (devtools rendering → emulate achromatopsia): is all meaning still clear?
```
