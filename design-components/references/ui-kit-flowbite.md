# Flowbite & Tailwind UI — wrapped as components

Two catalog-driven UI kits, both consumed *through* your own components. **Flowbite** is
a dependency: 600+ Tailwind components plus its own interactive JS — powerful, but the JS
can collide with Stimulus/Turbo. **Tailwind UI** (paid) is not a dependency at all: it's
copy-paste HTML you adapt into components. Wrapping either keeps call sites semantic and
keeps the kit swappable.

## Quick Pattern

### Flowbite (dependency + its JS)

```bash
grep -E "flowbite" package.json package-lock.json yarn.lock 2>/dev/null   # detect first
npm install flowbite   # confirm version/setup against Flowbite docs for your release
```

Register the plugin/source so its classes compile, then load its JS **once** (verify the
exact CSS + JS wiring against Flowbite's current docs):

```css
/* app/assets/tailwind/application.css (Tailwind v4) */
@import "tailwindcss";
@plugin "flowbite/plugin";          /* exact directive varies by version — check docs */
@source "../../node_modules/flowbite";   /* let Tailwind scan Flowbite's classes */
```

```js
// app/javascript/application.js — import Flowbite's JS (see the Turbo caveat below)
import "flowbite"
```

**Wrap a Flowbite component** so call sites stay semantic and its `data-` hooks live in
one place:

```erb
<%# app/components/alert_component.html.erb — Flowbite alert classes wrapped %>
<div class="flex items-center p-4 text-sm rounded-lg bg-blue-50 text-blue-800" role="alert">
  <%= content %>
</div>
```

### Tailwind UI (copy-paste, not a dependency)

There's nothing to `npm install`. You purchase a license, copy a component's HTML, and
**paste it into a component template**, swapping its hardcoded colors for your tokens:

```erb
<%# app/components/card_component.html.erb — pasted Tailwind UI markup, tokens substituted %>
<div class="rounded-card bg-surface shadow-md ring-1 ring-zinc-200 dark:ring-zinc-700">
  <div class="p-6"><%= content %></div>
</div>
```

## When to pick / not pick

- **Pick Flowbite** when you want a large catalog of prebuilt *interactive* components and
  can accept shipping its JS.
- **Pick Tailwind UI** when you'll buy and adapt premium, hand-crafted templates and want
  zero runtime dependency (it's just markup you own).
- **Not Flowbite** if its JS conflicts with your Hotwire setup and you'd rather drive
  behavior with Stimulus — prefer daisyUI ([ui-kit-daisyui.md](ui-kit-daisyui.md)) or
  hand-rolled ([component-anatomy.md](component-anatomy.md)).
- **Not Tailwind UI** if you can't take on the license cost or want a maintained
  dependency that updates itself — it's a snapshot you maintain after pasting.

## Deep Dive

- **Flowbite ships JS that can collide with Hotwire.** Flowbite auto-initializes
  components by scanning the DOM on `DOMContentLoaded`. Under **Turbo Drive**, page
  navigations don't fire that event, so components on Turbo-swapped pages may not
  initialize — and double-initialization can occur on cached restores. Prefer
  re-initializing on `turbo:load` (or wrapping Flowbite's init in a Stimulus controller's
  `connect()`), and confirm the current init API against Flowbite's docs. The base
  Turbo/Stimulus wiring is owned by [`../../rails-hotwire/SKILL.md`](../../rails-hotwire/SKILL.md);
  the *visual* interaction patterns are [`../../design-interactions/SKILL.md`](../../design-interactions/SKILL.md).
- **One init path, not two.** If Flowbite's JS and your Stimulus controllers both bind the
  same dropdown/modal, you get double toggles. Pick one owner per interactive component.
- **Tailwind UI is a snapshot you own.** Once pasted, it never updates — you maintain it.
  The upside: no dependency, no JS surprise, full control. The discipline: paste into a
  component, don't scatter the raw markup across views.
- **Substitute tokens on paste.** Both kits ship hardcoded palette utilities
  (`bg-blue-600`, `text-gray-900`). Replace them with token-generated classes
  (`bg-brand-600`, `bg-surface`) from
  [`../../design-foundations/references/tokens-tailwind-config.md`](../../design-foundations/references/tokens-tailwind-config.md)
  so theming and dark mode reach them.
- **Wrap, don't sprinkle.** Long Flowbite/Tailwind UI class strings repeated across views
  are unmaintainable. Put them in a ViewComponent/Phlex component
  ([viewcomponent.md](viewcomponent.md) / [phlex.md](phlex.md)) so the call site is one
  semantic line.
- **A11y is mostly there, verify it.** These kits include ARIA attributes, but pasted
  markup still needs the audit — names, focus order, contrast — per
  [`../../design-accessibility/SKILL.md`](../../design-accessibility/SKILL.md); don't
  assume.

## Common Pitfalls

- **Flowbite components dead after a Turbo visit** → its init ran on `DOMContentLoaded`,
  which Turbo Drive skips. Re-init on `turbo:load` or from a Stimulus `connect()`.
- **Double-bound interactions** → both Flowbite JS and Stimulus controlling the same
  widget. One owner per component.
- **Pasting Tailwind UI with its colors intact** → it ignores your tokens/dark mode; swap
  the palette utilities on paste.
- **Treating Tailwind UI as auto-updating** → it's a copy; track upstream changes manually
  if you care about them.
- **Skipping `@source`/content config** for Flowbite → its classes get tree-shaken away and
  components render unstyled. Ensure Tailwind scans the kit's files, then rebuild.

## Verify

```bash
# Build CSS and confirm the kit's classes compiled into the bundle:
bin/rails tailwindcss:build 2>/dev/null || bin/rails assets:precompile
grep -rqE "rounded-lg|ring-1|shadow-md" app/assets/builds public/assets 2>/dev/null \
  && echo "✓ component classes compiled"
# Boot + verify a Flowbite interactive component still initializes AFTER a Turbo visit:
bin/rails server -d && sleep 3
curl -fsS localhost:3000/ -o /tmp/p.html && grep -qE "role=\"alert\"|data-" /tmp/p.html && echo "✓ renders in page"
# Manual: click through to another page via a Turbo link, then operate the Flowbite
# dropdown/modal — it must still toggle (proves re-init on turbo:load works).
kill "$(cat tmp/pids/server.pid)"
# Then route to ../../design-accessibility/ to audit the pasted/imported markup.
```
