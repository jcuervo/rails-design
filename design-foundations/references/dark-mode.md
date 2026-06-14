# Dark mode

Three strategies: a **user-controllable class toggle** (the default), **OS preference
only** (zero JS), or **daisyUI `data-theme`**. The class toggle is recommended because
users expect to override their OS and have the choice persist. Stimulus does the
toggling; an inline head script prevents a flash of the wrong theme on first paint.

## Quick Pattern (class-based toggle — Recommended)

**Enable the `dark` variant.** Tailwind **v4** declares it in CSS; **v3** in JS config:

```css
/* v4 — app/assets/tailwind/application.css */
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));
```
```js
// v3 — tailwind.config.js
module.exports = { darkMode: "class", /* … */ };
```

**Anti-flash script** — set the class *before* the body renders (in `<head>`, above CSS):

```erb
<%# app/views/layouts/_theme_script.html.erb — rendered first in <head> %>
<script>
  (function () {
    var t = localStorage.theme;
    if (t === "dark" || (!t && matchMedia("(prefers-color-scheme: dark)").matches))
      document.documentElement.classList.add("dark");
  })();
</script>
```

**Stimulus toggle** (the plumbing for Stimulus controllers is `../../rails-hotwire/`):

```js
// app/javascript/controllers/theme_controller.js
import { Controller } from "@hotwired/stimulus"
export default class extends Controller {
  toggle() {
    const dark = document.documentElement.classList.toggle("dark")
    localStorage.theme = dark ? "dark" : "light"
  }
}
```
```erb
<button data-controller="theme" data-action="theme#toggle"
        aria-label="Toggle dark mode" class="btn btn-ghost">🌗</button>
```

Then style with `dark:` variants: `<body class="bg-white text-zinc-900 dark:bg-zinc-900 dark:text-zinc-100">`.

## When to pick / not pick

- **Class toggle** — default. User control + persistence + respects OS on first visit.
- **OS-only** (`@media (prefers-color-scheme: dark)`, no `dark` class) — when you want
  zero JS and no toggle; the user can't override.
- **daisyUI `data-theme`** — when daisyUI owns theming; toggle `data-theme="dark"`
  instead of a `.dark` class. Same Stimulus pattern, different attribute.

## Deep Dive

- **Token-level dark mode beats per-element `dark:`.** Define semantic tokens that flip
  under `.dark` (`--color-surface`, `--color-text`) so components stay
  `bg-surface text-text` and you set the palette once — fewer `dark:` classes scattered
  across views. (daisyUI does this for you.)
- **Persist + restore.** localStorage holds the explicit choice; absence means "follow
  OS." The head script must run before paint to avoid a flash — keep it inline, not in
  a bundled module.
- **Three-state toggle** (light / dark / system) is friendlier than two — store `"light"`,
  `"dark"`, or clear the key for system.
- **Turbo caveat.** With Turbo Drive, the `<head>` script runs on full loads; the class
  on `<html>` persists across Turbo visits because `<html>` isn't replaced. If you use
  `<meta name="color-scheme">`, keep it consistent so form controls/scrollbars match.
- **`color-scheme` property.** Set `color-scheme: light dark` (CSS or meta) so native
  controls, scrollbars, and `prefers-color-scheme` form widgets theme correctly.

## Common Pitfalls

- **Flash of wrong theme (FOUC)** → the toggle ran too late. The detection script must
  be inline in `<head>` *before* the stylesheet, not a deferred/bundled file.
- **v4 app using `darkMode: "class"`** in a (nonexistent) JS config → no effect; v4 uses
  `@custom-variant dark`. Detect the major.
- **Forgetting `dark:` pairs on text** → dark backgrounds with dark text. Theme tokens
  avoid this; raw utilities need both halves.
- **localStorage key drift** between the head script and the Stimulus controller →
  toggle and restore disagree. Use one key name.

## Verify

```bash
bin/rails tailwindcss:build 2>/dev/null || bin/rails assets:precompile
grep -rqE "\.dark|prefers-color-scheme|data-theme" app/assets/builds public/assets 2>/dev/null \
  && echo "✓ dark-mode styles compiled"
# Render: load the page, click the toggle → theme flips and persists across a reload
# (no flash). Set OS to dark with no stored choice → app starts dark.
```
