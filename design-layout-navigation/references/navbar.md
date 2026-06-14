# Top navbar

A horizontal top bar: brand on the left, primary links in the middle, a dropdown and
primary actions on the right. Wrap it in a semantic `<nav aria-label>`, keep it to ≈7
top items, and collapse to a hamburger on small screens (the responsive *layout* is
[responsive-nav.md](responsive-nav.md); the open/close *behavior* is design-interactions).

## Quick Pattern

```erb
<%# app/views/layouts/_navbar.html.erb — rendered inside <header> (app-shell.md) %>
<nav aria-label="Primary" class="mx-auto flex max-w-5xl items-center gap-6 px-4 py-3 sm:px-6">
  <%= link_to "Acme", root_path, class: "text-lg font-semibold tracking-tight" %>

  <%# Desktop links — hidden on mobile, shown from md up (responsive-nav.md) %>
  <ul class="hidden items-center gap-1 md:flex">
    <li><%= nav_link "Dashboard", dashboard_path %></li>   <%# nav_link: breadcrumbs-active-states.md %>
    <li><%= nav_link "Projects",  projects_path %></li>
    <li><%= nav_link "Team",      team_path %></li>
  </ul>

  <div class="ml-auto flex items-center gap-2">
    <%# Account dropdown — toggle behavior owned by design-interactions %>
    <details class="dropdown dropdown-end">
      <summary class="btn btn-ghost btn-sm"><%= current_user.name %></summary>
      <ul class="dropdown-content menu z-50 mt-2 w-48 rounded-box bg-base-100 p-2 shadow">
        <li><%= link_to "Settings", settings_path %></li>
        <li><%= button_to "Sign out", session_path, method: :delete, class: "w-full text-left" %></li>
      </ul>
    </details>

    <%= link_to "New project", new_project_path, class: "btn btn-primary btn-sm" %>

    <%# Hamburger — visible only below md; opens the mobile drawer (responsive-nav.md) %>
    <button class="btn btn-ghost btn-sm md:hidden" aria-label="Open menu"
            aria-controls="mobile-nav" aria-expanded="false"
            data-action="drawer#open">☰</button>
  </div>
</nav>
```

`<details>`/`<summary>` gives a keyboard-operable dropdown with zero JS; swap to the
kit's dropdown or a Stimulus controller when you need controlled open/close
([`../../design-interactions/references/drawers-dropdowns-tabs.md`](../../design-interactions/references/drawers-dropdowns-tabs.md)).

## When to pick / not pick

- **Top navbar** — default. Familiar, space-efficient, works for marketing + app, ideal
  for **≤7 top-level destinations**. Pairs with breadcrumbs for depth.
- **Not** for many sections or nested groups — a top bar with 12 items wraps and hides
  structure. Use a [sidebar](sidebar.md) (or a hybrid) when navigation is deep.
- **Dropdowns are for secondary items** (account, help) — don't bury primary destinations
  behind a click. Keep the main 3–7 links visible.

## Deep Dive

- **`<nav aria-label="Primary">`.** The label distinguishes this nav from others
  (breadcrumb, footer, pagination) for screen readers — required when a page has more
  than one `<nav>`. Use `aria-label`, not a visible heading. Full rules:
  [`../../design-accessibility/references/aria-patterns.md`](../../design-accessibility/references/aria-patterns.md).
- **Links are a list.** `<ul><li>` inside `<nav>` tells assistive tech how many items
  there are. Style the bullets off (`menu` / `list-none`); keep the semantics.
- **Active state** is non-optional — highlight the current section so users know where
  they are. The `nav_link` helper (and `current_page?` / path matching) lives in
  [breadcrumbs-active-states.md](breadcrumbs-active-states.md).
- **Brand is a link home.** Wrap the logo/wordmark in `link_to … root_path` with an
  accessible name; if it's an image, give it `alt`.
- **Actions vs navigation.** Primary actions (`New project`, sign out) are buttons/
  `button_to`, not nav links — a destructive or state-changing action should be a
  `POST`/`DELETE`, never a GET link.
- **Responsive split.** Desktop links carry `hidden md:flex`; the hamburger carries
  `md:hidden`. Only the *visibility* lives here — the drawer's open/close, focus trap, and
  Esc handling are owned by design-interactions ([responsive-nav.md](responsive-nav.md)).
- **UI kit classes.** If daisyUI/Flowbite is installed, use its `navbar`/`dropdown`/`menu`
  classes instead of hand-building (detect per the SKILL's Detect step); otherwise plain
  Tailwind flex is fine.
- **Sticky + width.** The navbar's max-width should match `<main>` so the brand lines up
  with page content. Stickiness lives on the wrapping `<header>` (see [app-shell.md](app-shell.md)).

## Common Pitfalls

- **`<div>` soup instead of `<nav>` + list** → no landmark, no item count for SR users.
  Use `<nav aria-label>` and `<ul>`.
- **Two `<nav>`s with no labels** → screen readers announce "navigation" twice with no way
  to tell them apart. Label each (`Primary`, `Breadcrumb`, `Footer`).
- **GET link for sign-out** → prefetching/crawlers can log users out. Use `button_to … method: :delete`.
- **Dropdown that opens on hover only** → unreachable by keyboard and touch. Open on
  click/Enter; `<details>` or a Stimulus toggle handles this.
- **Hamburger with no `aria-label`/`aria-expanded`** → an unlabeled icon button. Name it
  and reflect state (the behavior is in design-interactions, but the attributes belong here).
- **Too many top items** → the bar wraps and structure disappears. Move to a sidebar.

## Verify

```bash
bin/rails server -d && sleep 3
curl -fsS localhost:3000/ -o /tmp/nav.html -w "root=%{http_code}\n"
grep -qE '<nav[^>]*aria-label' /tmp/nav.html && echo "✓ labeled <nav> landmark"
grep -qE '<ul' /tmp/nav.html && echo "✓ links rendered as a list"
grep -qiE 'aria-label="Open menu"|aria-expanded' /tmp/nav.html && echo "✓ hamburger labeled"
kill "$(cat tmp/pids/server.pid)"
# Render: confirm ≤7 visible top links, the current section is highlighted, the account
# dropdown opens with Enter and closes with Esc, and below md the links hide and the
# hamburger shows. Drawer open/close behavior: ../../design-interactions/.
```
