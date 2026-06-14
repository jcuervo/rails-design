# Pagination UX (Pagy)

Pagy is the fastest, lightest pagination gem — the recommended default. The controller
slices the scope; a helper renders a styled nav. **Pagy's API drifts hard between majors**
(9.x → 43.x renumbered the project and turned the old `pagy_*_nav` view helpers into
`@pagy` instance methods, and moved config), so this file shows the *general shape* and
tells you to **confirm helper/config names against your installed version's docs** before
copying anything.

> Detect your version first — every command below depends on it:
>
> ```bash
> grep -E '^\s+pagy ' Gemfile.lock        # exact installed version, e.g. (43.2.x) or (9.x)
> bundle show pagy && bundle open pagy    # the version's own README/docs are the source of truth
> ```

## Quick Pattern

**Controller — same on every version:**

```ruby
# app/controllers/projects_controller.rb
class ProjectsController < ApplicationController
  include Pagy::Backend   # may be auto-included on newer majors — check your version

  def index
    @pagy, @projects = pagy(Project.order(created_at: :desc), limit: 20)
    #                  ^ older majors use `items:` instead of `limit:` — confirm
  end
end
```

**View — the helper name is version-specific. Confirm against your installed major:**

```erb
<%# Newer Pagy (≈v43): the nav renders from the @pagy object, but the exact helper/method
    name and styling variant changed across majors — do NOT copy a literal name here.
    Look it up for YOUR installed version (`bundle open pagy`, or the Pagy docs). %>
<%== @pagy_nav %>   <%# ← placeholder: replace with your version's actual nav helper/method %>
```

```erb
<%# Older Pagy (≈v9 and earlier): module helpers, include Pagy::Frontend %>
<%== pagy_nav(@pagy) %>          <%# or pagy_nav_js / a tailwind extra you required %>
<p class="text-sm text-base-content/70"><%== pagy_info(@pagy) %></p>
```

**Fully hand-rolled nav** (version-proof — you own the markup, Pagy just gives you the
page numbers via its series API; confirm the series accessor name):

```erb
<nav aria-label="Pagination" class="join">
  <% @pagy.series.each do |item| %>
    <% case item %>
    <% when Integer %>
      <%= link_to item, url_for(page: item), class: "join-item btn btn-sm" %>
    <% when String %>   <%# the current page comes back as a String %>
      <span aria-current="page" class="join-item btn btn-sm btn-active"><%= item %></span>
    <% when :gap %>
      <span class="join-item btn btn-sm btn-disabled">…</span>
    <% end %>
  <% end %>
</nav>
```

## When to pick / not pick

- **Pagy** — default for offset pagination: minimal memory, fast, no view bloat, Tailwind/
  daisyUI-friendly. Pick it unless another gem is already installed.
- **Kaminari / will_paginate** — **use what's installed.** If the lockfile already has one,
  use it (`@records = Model.page(params[:page]).per(20)` + `paginate @records` /
  `paginate @records`); don't add a second pagination gem. They ship more built-in view
  scaffolding but are heavier.
- **Keyset/cursor** — for very large or infinite-scroll datasets where `OFFSET` gets slow,
  or live feeds where rows shift. Pagy ships a keyset paginator; the method/option names
  are version-specific — confirm in your version's keyset guide.
- **Infinite scroll** — feed-style discovery only; keep a paginated/SEO fallback. The
  *append-on-scroll mechanics* are owned by
  [`../../design-interactions/references/infinite-scroll.md`](../../design-interactions/references/infinite-scroll.md).

## Deep Dive

- **Pagy is two halves.** A backend (`pagy(scope)` → `[@pagy, @records]`) and a frontend
  (the nav helpers). On older majors you `include Pagy::Backend` in the controller and
  `Pagy::Frontend` in a helper; newer majors auto-wire more. **Verify which with
  `bundle open pagy` — don't trust a blog post for a different major.**
- **Styled nav variants drifted the most.** Old Pagy required an "extra"
  (`require "pagy/extras/tailwind"`) for `pagy_tailwind_nav`/`pagy_bootstrap_nav`. The v43
  redesign turned helpers into `@pagy` instance methods with explicit names and changed how
  styling is selected. Treat any specific helper name in this doc as *illustrative* —
  grep the installed gem for the real one:
  ```bash
  ruby -e 'require "pagy"; puts Pagy.instance_methods(false).grep(/nav|series/).sort' 2>/dev/null
  grep -rhoE 'def (pagy_\w+|\w*nav\w*)' "$(bundle show pagy)/lib" | sort -u
  ```
- **Per-page (limit) UX.** Offer a small set (10/20/50) via a querystring param and pass it
  to `pagy(scope, limit: params[:per_page])` (option name `limit:` on new majors,
  `items:` on old — confirm). Persist the choice in the URL so it survives navigation and
  is shareable. Cap the max server-side so nobody requests `?per_page=100000`.
- **Config lives in an initializer** (`config/initializers/pagy.rb`) — default limit,
  overflow handling, enabled extras/variants. The keys moved in v43; generate or copy the
  initializer that ships with *your* version rather than reusing an old one.
- **`<%==` (raw) matters.** Nav helpers return HTML; render with `<%==` / `raw` /
  `.html_safe`, not `<%=`, or you'll see escaped tags. Hand-rolled markup with `link_to`
  needs no `raw`.
- **Accessibility.** Wrap the nav in `<nav aria-label="Pagination">`, mark the current page
  with `aria-current="page"`, and give prev/next links text or an `aria-label` (not just
  `‹`/`›`). Pagy's built-in nav may not do all of this — audit it against
  [`../../design-accessibility/references/aria-patterns.md`](../../design-accessibility/references/aria-patterns.md)
  or hand-roll the markup (shown above) to control it.
- **Tokens, not raw colours.** Style the page buttons with your daisyUI `join`/`btn`
  classes or component primitives from [`../../design-components/SKILL.md`](../../design-components/SKILL.md)
  so pagination matches the rest of the UI and themes/dark-mode correctly.
- **Counting can be the slow part.** A `COUNT(*)` on a huge table costs more than the page
  query. Pagy offers count-free/`countish` paginators — relevant at scale; check whether
  your version exposes one before optimizing.

## Common Pitfalls

- **Copying a helper name from a tutorial** for a different major → `NoMethodError`. The
  v9→v43 rename is exactly this trap. Confirm against the installed version every time.
- **`<%= pagy_nav %>`** (escaping) → literal `&lt;a&gt;` tags on the page. Use `<%==`/`raw`.
- **Adding a second pagination gem** when one's already in the lockfile → conflicting
  helpers and confusion. Detect and reuse the installed one.
- **Unbounded `per_page`** → a single request can pull the whole table. Validate and cap it.
- **Reusing an old `pagy.rb` initializer** across a major upgrade → unknown/renamed keys
  raise on boot. Regenerate it for the new version.
- **No `aria-current` / icon-only prev-next** → inaccessible pager. Add the current marker
  and accessible names.
- **Infinite scroll with no paginated fallback** → no deep links, no SEO, no way to reach
  page 40. Keep an offset/keyset route behind the scroll (see design-interactions).

## Verify

```bash
# 0) Pin the version so the rest matches your docs:
grep -E '^\s+pagy ' Gemfile.lock
ruby -e 'require "pagy"; puts Pagy::VERSION' 2>/dev/null

bin/rails server -d && sleep 3
# Hit a paginated index (adjust the path); page 2 must change the result set:
curl -fsS "localhost:3000/projects?page=2" -o /tmp/pg.html -w "page2=%{http_code}\n"
grep -qE '<nav[^>]*aria-label="Pagination"' /tmp/pg.html && echo "✓ labeled pagination nav"
grep -qE 'aria-current="page"'              /tmp/pg.html && echo "✓ current page marked"
grep -qE 'page=3|page=1'                    /tmp/pg.html && echo "✓ page links rendered"
kill "$(cat tmp/pids/server.pid)"
# Render: confirm the nav is styled with your kit's classes, prev/next have accessible
# names, the per-page control updates the URL, and page 2 shows different records than
# page 1. Append-on-scroll instead? → ../../design-interactions/references/infinite-scroll.md
```
