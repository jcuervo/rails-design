# Sidebar & hybrid layout

A vertical sidebar nav scales to many sections and nested groups where a top bar can't —
the classic dashboard/admin shell. This covers the sidebar itself (grouped sections,
collapsible, scroll behavior) and the **hybrid** layout (a top bar for global actions
plus a sidebar for sections).

## Quick Pattern (sidebar shell)

```erb
<%# app/views/layouts/admin.html.erb — a per-section layout (see app-shell.md) %>
<body class="min-h-dvh bg-base-100 text-base-content">
  <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-3">Skip to content</a>

  <div class="flex min-h-dvh">
    <%# Sidebar: fixed width, own scroll, hidden on mobile (responsive-nav.md owns the drawer) %>
    <nav aria-label="Sections"
         class="hidden w-64 shrink-0 overflow-y-auto border-r border-base-300 p-4 md:block">
      <%= link_to "Acme Admin", admin_root_path, class: "mb-6 block text-lg font-semibold" %>

      <% nav_section "Workspace" do %>
        <%= nav_link "Dashboard", admin_root_path %>   <%# nav_link: breadcrumbs-active-states.md %>
        <%= nav_link "Projects",  admin_projects_path %>
      <% end %>

      <% nav_section "Settings" do %>
        <%= nav_link "Team",     admin_team_path %>
        <%= nav_link "Billing",  admin_billing_path %>
      <% end %>
    </nav>

    <div class="flex min-w-0 flex-1 flex-col">
      <header class="sticky top-0 z-30 border-b border-base-300 bg-base-100/90 backdrop-blur">
        <%= render "layouts/topbar" %>   <%# hybrid: global search/account live here (navbar.md) %>
      </header>
      <main id="main" tabindex="-1" class="flex-1 overflow-y-auto p-6">
        <%= yield %>
      </main>
    </div>
  </div>
</body>
```

A small helper renders a labeled group:

```ruby
# app/helpers/navigation_helper.rb
def nav_section(title, &block)
  tag.div class: "mb-6" do
    tag.p(title, class: "mb-2 px-2 text-xs font-semibold uppercase text-base-content/50") +
      tag.ul(capture(&block), class: "menu space-y-1")
  end
end
```

For a **collapsible** group, reach for `<details open>`/`<summary>` (keyboard-operable,
no JS) or a Stimulus toggle when you need controlled state — the toggle mechanics belong
to [`../../design-interactions/SKILL.md`](../../design-interactions/SKILL.md).

## When to pick / not pick

- **Sidebar** — when navigation is **deep or grouped**: dashboards, admin, settings, apps
  with many sections. Vertical space scales to a dozen+ items with headers; a top bar
  can't. Costs horizontal space, so it's weak on marketing/content pages.
- **Top navbar** — pick instead for ≤7 destinations and any marketing surface
  ([navbar.md](navbar.md)).
- **Hybrid (navbar + sidebar)** — large apps that need *both*: a top bar for global
  concerns (search, account, environment switcher) and a sidebar for section nav. More
  layout complexity; use only when one bar genuinely can't hold both.

## Deep Dive

- **The shell is flex (or grid).** `flex min-h-dvh` with a fixed-width sidebar
  (`w-64 shrink-0`) and a `flex-1 min-w-0` content column. `min-w-0` on the content column
  is what lets long content/tables shrink instead of overflowing the viewport.
- **Independent scroll.** Give the sidebar and `<main>` their own `overflow-y-auto` so a
  long nav scrolls without moving the page, and a long page doesn't scroll the nav. Pin
  the brand/topbar with `sticky top-0`.
- **Group with headings + lists.** Each group is a labeled `<ul>` (the `nav_section`
  helper). The whole thing is one `<nav aria-label="Sections">`; the *label* differentiates
  it from the topbar nav for SR users (rules in
  [`../../design-accessibility/references/aria-patterns.md`](../../design-accessibility/references/aria-patterns.md)).
- **Active state** highlights the current item *and* its parent group so users keep their
  place in a deep tree — uses the same `current_page?`/path-prefix logic and
  `aria-current="page"` as [breadcrumbs-active-states.md](breadcrumbs-active-states.md).
- **Collapsible sidebar (rail).** A "collapse to icons" toggle saves space on smaller
  desktops: store the collapsed state (a cookie or `localStorage`) and swap `w-64` ↔
  `w-16`, hiding labels. The toggle's *behavior* is design-interactions; keep tooltips on
  the icons so a collapsed rail stays usable.
- **Mobile = drawer, not a squeezed sidebar.** Below `md` the sidebar is `hidden`; the
  same nav slides in from a hamburger. The drawer *layout* is [responsive-nav.md](responsive-nav.md);
  open/close/focus-trap is design-interactions.
- **Hybrid division of labor.** Topbar = global (brand, search, account, actions);
  sidebar = sections. Don't duplicate the same links in both. The topbar is a normal
  [navbar.md](navbar.md) rendered inside the content column's `<header>`.

## Common Pitfalls

- **No `min-w-0` on the content column** → wide tables/`<pre>` blow out the layout and
  add a horizontal scrollbar to the whole page. Add `min-w-0`.
- **One giant scroll** → sidebar and content share a scrollbar, so scrolling a long page
  drags the nav out of view. Give each its own `overflow-y-auto`.
- **Unlabeled `<nav>`s** → screen readers can't tell the sidebar from the topbar. Label
  both (`Sections`, `Primary`).
- **Sidebar visible on mobile** → it eats the whole narrow screen. `hidden md:block` and
  fall back to the drawer.
- **Active highlight on the leaf only** → in a deep tree the user loses the parent group.
  Highlight the ancestor section too.
- **Collapsed rail with no labels or tooltips** → unlabeled icons. Keep `aria-label`/title
  on each icon link.

## Verify

```bash
bin/rails server -d && sleep 3
# Hit a page that uses the sidebar layout (adjust the path to your app):
curl -fsS localhost:3000/admin -o /tmp/side.html -w "admin=%{http_code}\n"
grep -qE '<nav[^>]*aria-label' /tmp/side.html && echo "✓ labeled sidebar <nav>"
grep -qE 'overflow-y-auto'     /tmp/side.html && echo "✓ independent scroll regions"
grep -qE 'aria-current'        /tmp/side.html && echo "✓ active item marked"
kill "$(cat tmp/pids/server.pid)"
# Render: confirm the sidebar scrolls independently of content, the current section +
# its group are highlighted, a wide table doesn't overflow the viewport, and below md
# the sidebar collapses to a hamburger/drawer (behavior: ../../design-interactions/).
```
