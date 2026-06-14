# Infinite scroll / load-more

Append the next page of a long list as the user nears the end — via Turbo Streams, with a
Pagy-paginated next page appended by `turbo_stream.append`, triggered either by a Stimulus
IntersectionObserver (true infinite scroll) or a "Load more" link/frame (explicit). The
non-negotiable: **keep a real paginated fallback** with crawlable next-page links for
findability/SEO and no-JS users, and **announce** appended content so SR users aren't left
behind. Turbo Stream/Frame mechanics are
[../../rails-hotwire/SKILL.md](../../rails-hotwire/SKILL.md); the pagination gem itself
(Pagy) is [../../design-layout-navigation/references/pagination-pagy.md](../../design-layout-navigation/references/pagination-pagy.md).

## Quick Pattern (Pagy + IntersectionObserver → `turbo_stream.append`)

A sentinel at the end of the list loads the next page when it scrolls into view; the
response appends rows and replaces the sentinel with the next one (or removes it on the
last page). **The sentinel is a real next-page link** — that's the SEO/no-JS fallback.

```erb
<%# index.html.erb — the list lives in a stable container we append into %>
<div id="items"><%= render @items %></div>

<%# sentinel = the crawlable "next page" link, observed by Stimulus when JS is on %>
<% if @pagy.next %>
  <div id="load-more"
       data-controller="infinite-scroll"
       data-infinite-scroll-url-value="<%= url_for(page: @pagy.next, format: :turbo_stream) %>">
    <%# degrades to a plain, crawlable link with no JS %>
    <%= link_to "Load more", url_for(page: @pagy.next), rel: "next", class: "btn" %>
  </div>
<% end %>
```

```erb
<%# index.turbo_stream.erb — append rows, then swap the sentinel for the next page's %>
<%= turbo_stream.append "items", partial: "items/item", collection: @items %>
<% if @pagy.next %>
  <%= turbo_stream.replace "load-more", partial: "items/load_more", locals: { pagy: @pagy } %>
<% else %>
  <%= turbo_stream.remove "load-more" %>
<% end %>
<%# announce the append for SR users (shared live region) %>
<%= turbo_stream.update "a11y-status" do %>Loaded <%= @items.size %> more.<% end %>
```

```js
// app/javascript/controllers/infinite_scroll_controller.js
import { Controller } from "@hotwired/stimulus"
export default class extends Controller {
  static values = { url: String }
  connect() {
    this.observer = new IntersectionObserver((entries) => {
      if (entries[0].isIntersecting) { this.observer.disconnect(); this.#load() }
    })
    this.observer.observe(this.element)
  }
  disconnect() { this.observer?.disconnect() }
  #load() {
    fetch(this.urlValue, { headers: { Accept: "text/vnd.turbo-stream.html" } })
      .then((r) => r.text())
      .then((html) => Turbo.renderStreamMessage(html))
  }
}
```

The controller pages on **scroll**; the same endpoint, hit by the plain `Load more` link
(or by a crawler), returns HTML with a real `rel="next"` link. The live-region announce
("Loaded N more") is the
[../../design-accessibility/references/focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md)
contract — append into a persistent region, never move focus to the new rows mid-scroll.

> Pagy's API drifts across majors (`@pagy.next`, helper names, the keyset/`Pagy::Keyset`
> path for large tables). **Confirm the exact API against your installed Pagy version** —
> detect it and read [../../design-layout-navigation/references/pagination-pagy.md](../../design-layout-navigation/references/pagination-pagy.md)
> rather than hard-coding helpers here.

## When to pick / not pick

- **IntersectionObserver infinite scroll** — for feeds and exploratory browsing where
  continuous flow matters and there's no "footer" the user needs to reach. Pair it with a
  fallback link.
- **"Load more" link / Turbo Frame** — when you want explicit user control, a reachable
  footer, or simpler behavior. A `turbo_frame_tag` whose `src` is the next page (advanced
  on click) is the lowest-JS version. Often the better default — less surprising,
  keyboard-friendly, no scroll hijack.
- **Plain pagination (no infinite scroll)** — for content where findability/SEO,
  deep-linking to a page, and "get to the footer" dominate (search results, catalogs,
  anything indexed). Keep this as the fallback even when you add infinite scroll.
- **Don't** infinite-scroll a page with an important footer (it becomes unreachable) or
  primary SEO-landing content without a crawlable paginated path.

## Deep Dive

- **Keep the paginated fallback real.** The sentinel/"Load more" must be an actual
  `<a href="?page=N" rel="next">` that returns a full, crawlable page when requested as
  HTML. That single link is your no-JS path, your SEO path, and your keyboard path — don't
  replace it with a JS-only trigger.
- **Append into a stable container.** Render the list inside `#items` and only ever
  `turbo_stream.append` into it; replace/remove the **sentinel** separately so the next
  trigger carries the next page number. Disconnect the observer once it fires so you don't
  double-load.
- **Announce, don't focus.** New rows arriving below the fold should be announced via the
  shared live region ("Loaded N more" / "End of list") — but **must not** steal focus;
  yanking focus mid-scroll is disorienting. Background-style append, not a focus move.
- **Keyboard reachability.** With pure scroll-triggered loading, keyboard/AT users who tab
  to the end need a way to load more — keep the visible "Load more" link focusable as the
  manual trigger even when the observer exists.
- **Stop at the last page.** When `@pagy.next` is nil, `turbo_stream.remove` the sentinel
  and optionally announce "End of list" — otherwise the observer keeps firing on an empty
  endpoint.
- **Restore on back-nav.** Infinite scroll loses appended pages on back navigation unless
  you handle scroll/position restoration; a "Load more" link with real URLs sidesteps this.
  This is a known infinite-scroll cost — weigh it against plain pagination.
- **Pagy specifics are detect-driven.** Counts, `@pagy.next`, and large-table strategies
  (keyset/cursor) vary by version; route to
  [../../design-layout-navigation/references/pagination-pagy.md](../../design-layout-navigation/references/pagination-pagy.md)
  and confirm against the installed gem.

## Common Pitfalls

- **No crawlable fallback** → content invisible to search engines and unreachable without
  JS. Always ship the real `rel="next"` paginated link.
- **Observer never disconnected** → fires repeatedly and double-appends pages. Disconnect
  after it triggers; re-observe the *new* sentinel.
- **Appended content not announced** → SR users never learn more loaded. Update the shared
  live region.
- **Stealing focus to new rows** → disorients mid-scroll. Announce via live region, keep
  focus put.
- **Unreachable footer** → infinite scroll buries footer links forever. Don't infinite-
  scroll pages whose footer matters; use "Load more"/pagination.
- **Hard-coded Pagy helpers** → break on a Pagy major bump. Detect the version; defer to
  the pagination reference.

## Verify

```bash
bin/rails server -d && sleep 3
# page 1 must contain a CRAWLABLE next-page link (the fallback):
curl -fsS "localhost:3000/items" -o /tmp/p1.html
grep -qE 'rel="next"|href="[^"]*page=2' /tmp/p1.html && echo "✓ crawlable next-page link present (SEO/no-JS fallback)"
grep -q 'data-controller="infinite-scroll"' /tmp/p1.html && echo "✓ infinite-scroll trigger wired"
# the turbo_stream response appends and re-points the sentinel:
curl -fsS "localhost:3000/items?page=2" -H "Accept: text/vnd.turbo-stream.html" -o /tmp/p2.html
grep -qE 'turbo-stream action="append" target="items"' /tmp/p2.html && echo "✓ next page appends into list"
grep -qE 'action="(replace|remove)" target="load-more"' /tmp/p2.html && echo "✓ sentinel advanced/removed"
grep -qE 'target="a11y-status"' /tmp/p2.html && echo "✓ append announced in live region"
kill "$(cat tmp/pids/server.pid)"
# System test (Turbo needs a JS driver — ../../rails-testing/SKILL.md):
#   visit items_path; assert_selector ".item", count: 25
#   scroll_to find("#load-more")     # observer fires
#   assert_selector ".item", count: 50
#   # no-JS / rack-test: the "Load more" link navigates to ?page=2 and renders page 2
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
```
