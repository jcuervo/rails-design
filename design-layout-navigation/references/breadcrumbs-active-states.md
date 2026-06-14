# Breadcrumbs & active states

Two ways users keep their place: **breadcrumbs** show the path *to* the current page;
**active-link highlighting** shows *which* nav item is current. Both carry
`aria-current="page"` plus a visible marker — colour alone isn't enough. A tiny
`nav_link` helper centralizes the active logic so every nav stays consistent.

## Quick Pattern

**Active-link helper** — one place that decides "is this the current page?":

```ruby
# app/helpers/navigation_helper.rb
def nav_link(text, path, **opts)
  active = current_page?(path) || request.path.start_with?("#{path}/")
  classes = class_names("block rounded px-3 py-2 hover:bg-base-200",
                        "bg-base-200 font-semibold text-primary" => active)
  link_to text, path,
          class: classes,
          aria: { current: ("page" if active) },   # nil → attribute omitted
          **opts
end
```

`current_page?(path)` matches the exact URL; the `start_with?("#{path}/")` keeps a
*section* highlighted on its child pages (e.g. `/projects` stays active on `/projects/42`).

**Breadcrumbs** — a labeled `<nav>` wrapping an ordered list, last crumb is `aria-current`:

```erb
<%# app/views/shared/_breadcrumbs.html.erb — render with a crumbs array %>
<nav aria-label="Breadcrumb" class="text-sm">
  <ol class="flex flex-wrap items-center gap-1 text-base-content/70">
    <% crumbs.each_with_index do |(label, path), i| %>
      <li class="flex items-center gap-1">
        <% if path && i < crumbs.size - 1 %>
          <%= link_to label, path, class: "hover:underline" %>
          <span aria-hidden="true" class="text-base-content/40">/</span>
        <% else %>
          <span aria-current="page" class="font-medium text-base-content"><%= label %></span>
        <% end %>
      </li>
    <% end %>
  </ol>
</nav>
```

```erb
<%# in a page (or driven from content_for in the layout — app-shell.md) %>
<%= render "shared/breadcrumbs",
      crumbs: [["Home", root_path], ["Projects", projects_path], [@project.name, nil]] %>
```

## When to pick / not pick

- **Active highlighting** — always. Every primary nav must show the current section; it's
  a baseline usability requirement, not a nicety.
- **Breadcrumbs** — when hierarchy is **more than two levels deep** (Home › Projects ›
  Project › Settings). They're redundant on flat apps; skip them there.
- **Not** breadcrumbs *as* the primary nav — they're a secondary "you are here / go up"
  trail, not a replacement for the navbar/sidebar.

## Deep Dive

- **`aria-current="page"` is the contract.** It's the programmatic "this is the current
  page" for assistive tech. Put it on the active nav link and the last breadcrumb. The
  full a11y rationale: [`../../design-accessibility/references/aria-patterns.md`](../../design-accessibility/references/aria-patterns.md).
- **Don't signal with colour alone** (WCAG 1.4.1). Pair the active colour with weight
  (`font-semibold`), a left border/underline, or a background so the cue survives
  colour-blindness and high-contrast modes.
- **Exact vs section match.** `current_page?` is exact; for a section that should stay lit
  on its children, match a path prefix (`request.path.start_with?("#{path}/")`) — guard
  against `/` matching everything by treating root specially. For querystring-sensitive
  pages, `current_page?(path)` already compares the full path+params.
- **`class_names` / `class_names`** (aliased as `cn` in some apps) builds the class string
  from a hash of `"class" => condition` — cleaner than string interpolation and the
  idiomatic Rails way.
- **`aria: { current: nil }` omits the attribute.** Rails drops `nil`/`false` aria values,
  so the same helper renders `aria-current="page"` when active and nothing when not.
- **Breadcrumbs are `<nav aria-label="Breadcrumb"> > <ol>`.** Ordered list because order
  is meaningful; separators (`/`, `›`) are `aria-hidden` decoration (or CSS `::before`) so
  SR users don't hear "slash" between every crumb.
- **Build crumbs from the route, not by hand on every page.** Derive them from the
  controller/resource (or a `breadcrumb` DSL gem) and pass via `content_for :breadcrumbs`
  so the layout renders them in one place.

## Common Pitfalls

- **Active state by colour only** → invisible to colour-blind users and in forced-colors
  mode. Add weight/border/background.
- **No `aria-current`** → sighted users see the highlight, SR users get nothing. Add it.
- **Naïve `request.path == path`** that misses child pages → the section un-highlights on
  detail pages. Use the exact-or-prefix match.
- **Root link always active** → `start_with?("/")` matches every path. Special-case root
  with `current_page?(root_path)` only.
- **Breadcrumb separators as real text in the list** → screen readers read "Home slash
  Projects slash". Make separators `aria-hidden` (or CSS).
- **Last crumb a link to itself** → confusing. Render it as plain `aria-current="page"`
  text, not a link.

## Verify

```bash
bin/rails server -d && sleep 3
# Visit a nested page so a section + breadcrumb are active (adjust the path):
curl -fsS localhost:3000/projects -o /tmp/crumb.html -w "projects=%{http_code}\n"
grep -qE 'aria-current="page"'            /tmp/crumb.html && echo "✓ aria-current on active item"
grep -qE '<nav[^>]*aria-label="Breadcrumb"' /tmp/crumb.html && echo "✓ labeled breadcrumb nav"
grep -qE '<ol'                            /tmp/crumb.html && echo "✓ breadcrumbs are an ordered list"
kill "$(cat tmp/pids/server.pid)"
# Render: navigate Home → a section → a detail page; confirm the section link stays
# highlighted (colour AND weight/border) on child pages, the breadcrumb trail grows, and
# the last crumb is non-link text. Full ARIA audit: ../../design-accessibility/.
```
