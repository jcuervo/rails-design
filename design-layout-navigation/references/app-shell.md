# App shell

The application shell is the chrome every page sits inside: one
`app/views/layouts/application.html.erb` with `<header>`/`<main id="main">`/`<footer>`
landmarks, a skip link, a constrained content width, and named content regions a page
fills with `content_for`. Start with **one app-wide layout**; split into per-section
layouts only when sections truly diverge.

## Quick Pattern (app-wide layout + content regions — Recommended)

```erb
<%# app/views/layouts/application.html.erb %>
<!DOCTYPE html>
<html lang="en">
  <head>
    <title><%= content_for?(:title) ? yield(:title) : "Acme" %></title>
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <%= stylesheet_link_tag "application", "data-turbo-track": "reload" %>
    <%= javascript_importmap_tags %>
  </head>
  <body class="min-h-dvh bg-base-100 text-base-content antialiased">
    <%# Skip link — first focusable element. Rationale + rules: see design-accessibility %>
    <a href="#main"
       class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-3 focus:bg-base-100">
      Skip to content
    </a>

    <header class="sticky top-0 z-40 border-b border-base-300 bg-base-100/90 backdrop-blur">
      <%= render "layouts/navbar" %>   <%# navbar.md %>
    </header>

    <main id="main" tabindex="-1" class="mx-auto w-full max-w-5xl px-4 py-8 sm:px-6">
      <% if content_for?(:title) || content_for?(:actions) %>
        <div class="mb-6 flex items-center justify-between gap-4">
          <h1 class="text-2xl font-semibold tracking-tight"><%= yield(:title) %></h1>
          <div class="flex items-center gap-2"><%= yield(:actions) %></div>
        </div>
      <% end %>
      <%= yield %>
    </main>

    <footer class="border-t border-base-300 py-8 text-sm text-base-content/70">
      <div class="mx-auto max-w-5xl px-4 sm:px-6">© <%= Date.current.year %> Acme</div>
    </footer>
  </body>
</html>
```

A page fills the regions; the body flows into the default `yield`:

```erb
<%# app/views/projects/index.html.erb %>
<% content_for :title, "Projects" %>
<% content_for :actions do %>
  <%= link_to "New project", new_project_path, class: "btn btn-primary" %>
<% end %>

<div class="grid gap-4 sm:grid-cols-2"><%# page body … %></div>
```

## When to pick / not pick

- **One app-wide layout + content regions** — default. Consistent chrome everywhere, one
  place to change the header/footer, and pages only declare their title/actions/body.
- **Per-section layouts** (`layout "admin"`) — when marketing, the signed-in app, and
  admin genuinely diverge in chrome (different nav, width, no footer). Keep the shared
  bits in partials (`render "layouts/navbar"`) so the layouts don't drift apart.
- **Not** a place for per-page one-off `<html>` scaffolding — that's how landmarks and the
  skip link get dropped on some pages. Everything routes through the shell.

Set a section layout on a controller:

```ruby
# app/controllers/admin/base_controller.rb
class Admin::BaseController < ApplicationController
  layout "admin"   # → app/views/layouts/admin.html.erb (its own shell, shared partials)
end
```

## Deep Dive

- **Landmarks are the skeleton.** Exactly one `<header>`, one `<main id="main">`, one
  `<footer>` per page; nav lives in `<nav>` (see [navbar.md](navbar.md)). The
  `id="main"` + `tabindex="-1"` is the skip-link target. The *why* and the full landmark
  rules live in [`../../design-accessibility/references/keyboard-navigation.md`](../../design-accessibility/references/keyboard-navigation.md)
  and `../../design-accessibility/references/aria-patterns.md` — implement the markup
  here, defer the rules there.
- **Content width.** Constrain the readable column with `max-w-*` on `<main>` (or a
  `container mx-auto`); full-bleed sections opt out by living outside it. Pair the
  max-width with responsive padding (`px-4 sm:px-6`) so content never touches the edge.
- **Named regions over conditionals.** `content_for :title` / `:actions` / `:sidebar`
  lets a page declare chrome without the layout knowing about each page. Guard with
  `content_for?(:title)` so the title row collapses when a page sets nothing. `yield(:x)`
  reads what a page stored; bare `yield` is the body.
- **Sticky header.** `sticky top-0 z-40` keeps the bar pinned; add a translucent
  background + `backdrop-blur` so content scrolling under it stays legible. Give the
  skip target `scroll-margin-top` (or `scroll-mt-20` on `#main`) so a sticky bar doesn't
  cover freshly focused content — WCAG 2.4.11, detailed in design-accessibility.
- **`min-h-dvh` over `min-h-screen`** so the footer sits at the bottom on short pages and
  `dvh` accounts for mobile browser chrome. For a sticky footer use a column flex body
  (`flex flex-col` + `flex-1` on `<main>`).
- **Tokens, not raw hex.** `bg-base-100`/`text-base-content` (daisyUI) or your semantic
  tokens from [`../../design-foundations/SKILL.md`](../../design-foundations/SKILL.md)
  keep the shell theme- and dark-mode-aware without scattered `dark:` pairs.
- **One layout, many partials.** `render "layouts/navbar"`, `"layouts/footer"`,
  `"layouts/flash"` keep `application.html.erb` short and let a section layout reuse them.

## Common Pitfalls

- **Two parallel layouts** that both define the shell → they drift. Extend the existing
  `application.html.erb`; factor shared chrome into partials before adding a section layout.
- **No `<main id="main">`** → the skip link has nothing to jump to and SR users can't
  reach content. The id + landmark are mandatory.
- **Title set with an instance variable** (`@title`) read in the layout → brittle and
  order-dependent. Use `content_for`/`yield(:title)`.
- **Sticky header with no `z-index`** → page content renders over it on scroll. Set
  `z-40` (and keep overlays/menus above it).
- **Full-width body text.** A `<main>` with no `max-w-*` gives 200-character lines on wide
  screens — unreadable. Constrain the column (see typography in design-foundations).
- **Forgetting `lang` on `<html>`** → screen readers guess pronunciation. Set it.

## Verify

```bash
bin/rails server -d && sleep 3
curl -fsS localhost:3000/ -o /tmp/shell.html -w "root=%{http_code}\n"
grep -qE '<main[^>]*id="main"' /tmp/shell.html && echo "✓ <main id=\"main\"> landmark"
grep -qE '<header|<footer'      /tmp/shell.html && echo "✓ header + footer landmarks"
grep -qiE 'skip to content|href="#main"' /tmp/shell.html && echo "✓ skip link present"
grep -qE 'max-w-|container'      /tmp/shell.html && echo "✓ content width constrained"
kill "$(cat tmp/pids/server.pid)"
# Render: confirm one title row driven by content_for(:title), the footer sits at the
# bottom on a short page, and the header stays pinned while scrolling. Then run the full
# landmark audit in ../../design-accessibility/.
```
