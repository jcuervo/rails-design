# Empty states

The zero-data screen is a design surface, not an afterthought — every list, search result,
and dashboard needs a designed empty state with a clear next action. The anatomy is
consistent: an illustration or icon, a headline, supporting text, and a **primary
call-to-action**. The crucial design decision is *which* empty you're in:
empty-because-new (first run), empty-because-filtered (no search results), or
empty-because-error — they want different copy and different actions. Build the pieces from
[../../design-components/SKILL.md](../../design-components/SKILL.md).

## Quick Pattern

Branch on the cause; render a shared empty-state component with the right content.

```erb
<%# index.html.erb — choose the empty variant by cause %>
<% if @projects.any? %>
  <%= render @projects %>
<% elsif params[:q].present? %>
  <%# empty-because-FILTERED: keep the query, offer to clear it %>
  <%= render "shared/empty_state",
        icon: "search", heading: "No projects match “#{params[:q]}”",
        body: "Try a different term or clear the filter.",
        cta_label: "Clear search", cta_path: projects_path %>
<% else %>
  <%# empty-because-NEW: invite the first action %>
  <%= render "shared/empty_state",
        icon: "folder-plus", heading: "No projects yet",
        body: "Create your first project to get started.",
        cta_label: "New project", cta_path: new_project_path %>
<% end %>
```

```erb
<%# app/views/shared/_empty_state.html.erb — illustration + headline + text + CTA %>
<div class="mx-auto max-w-md py-12 text-center">
  <%# Decorative icon: aria-hidden and NO role="img" (a hidden node shouldn't also be
      announced). Use whatever icon helper your app already has — an inline <svg>,
      image_tag, heroicon, or inline_svg_tag if that gem is installed. %>
  <svg class="mx-auto h-12 w-12 text-zinc-400" aria-hidden="true"><%# icon "#{icon}" %></svg>
  <h2 class="mt-4 text-lg font-semibold"><%= heading %></h2>
  <p class="mt-1 text-sm text-zinc-500"><%= body %></p>
  <%# the CTA is a real link/button — keyboard reachable, descriptive name %>
  <%= link_to cta_label, cta_path, class: "btn btn-primary mt-6 inline-flex" %>
</div>
```

The illustration is decorative (`aria-hidden="true"` / empty `alt`) — the heading carries
the meaning. The CTA must be a real `<a>`/`<button>` with a descriptive label (not "Click
here"); its accessibility links to
[../../design-accessibility/SKILL.md](../../design-accessibility/SKILL.md).

## When to pick / not pick

- **Always design the empty state** for any collection view, search/filter result, and
  dashboard. "Just show nothing" is a dead end that reads as broken.
- **Distinguish the three causes** — don't reuse one generic "Nothing here." First-run
  invites creation; no-results offers to broaden/clear the filter; error explains and
  offers retry. Same component, different content.
- **Skip the big empty state** for trivially small/inline regions where a one-line "None
  yet" is enough — reserve the full illustration + CTA for primary surfaces.
- **Don't confuse empty with loading.** A pending fetch is a skeleton
  ([loading-skeleton-states.md](loading-skeleton-states.md)); empty is the resolved
  zero-result.

## Deep Dive

- **Empty-because-new (first run).** The user has done nothing yet. Be encouraging and
  action-forward: a primary CTA that performs the core first action ("Create your first
  project", "Invite a teammate"). This is onboarding — make the path obvious.
- **Empty-because-filtered (no results).** The user searched/filtered and nothing matched.
  **Don't** show the first-run "create" CTA — it's the wrong action. Echo the query, and
  offer to clear/broaden the filter or adjust the search. Preserve their input.
- **Empty-because-error.** The fetch failed (network, server, permission). Say so plainly,
  don't blame the user, and offer **retry** (and a path forward if retry won't help). Keep
  it visually distinct from the benign empties (e.g. an alert tone) so it's not mistaken
  for "no data."
- **Anatomy.** Icon/illustration (decorative) → headline (states the situation) →
  supporting text (what to do / why) → one **primary** CTA (optionally a secondary). Keep
  the headline scannable and the body short.
- **Build from components & tokens.** The empty-state shell is a component
  ([../../design-components/SKILL.md](../../design-components/SKILL.md)); the button is your
  shared button; colors/spacing come from
  [../../design-foundations/SKILL.md](../../design-foundations/SKILL.md). Don't hand-roll a
  one-off palette.
- **CTA a11y.** The call-to-action is a real link/button (keyboard reachable, focusable),
  with a label that describes the action out of context ("New project", not "Add"). For an
  icon-only CTA, give it an `aria-label`
  ([../../design-accessibility/references/aria-patterns.md](../../design-accessibility/references/aria-patterns.md)).
- **No-results vs filtered list.** When a filter empties a list that has a live region
  (e.g. search-as-you-type), announce the result count so SR users hear "No results"
  ([../../design-accessibility/references/focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md)).

## Common Pitfalls

- **One generic empty for all causes** → "create" shown on a no-results screen, or a curt
  "Nothing here" on first run. Branch on the cause.
- **No CTA / dead-end** → the user sees emptiness with no way forward. Always offer the
  next action (or "clear filter"/"retry").
- **Error masquerading as empty** → a failed load shows the friendly "no data yet" and the
  user never learns it broke. Detect and surface errors distinctly with retry.
- **Decorative illustration announced** → SR users hear a meaningless image name. Mark it
  `aria-hidden`/empty `alt`; let the heading carry meaning.
- **Vague CTA label** ("Click here", "Go") → fails out-of-context reading. Use an
  action-descriptive label.
- **Losing the user's query** on a no-results screen → they retype from scratch. Preserve
  and echo it.

## Verify

```bash
bin/rails server -d && sleep 3
# first-run empty (no data): seed an empty collection and load the index
curl -fsS localhost:3000/projects -o /tmp/empty.html
grep -qE 'No projects yet|first project' /tmp/empty.html && echo "✓ first-run empty state renders"
grep -qE '<a [^>]*href="[^"]*projects/new"|New project' /tmp/empty.html && echo "✓ primary CTA present and is a link"
# no-results empty (filtered): pass a query that matches nothing
curl -fsS "localhost:3000/projects?q=zzz_no_match" -o /tmp/nores.html
grep -qE 'No projects match|Clear search' /tmp/nores.html && echo "✓ no-results empty state (distinct from first-run)"
kill "$(cat tmp/pids/server.pid)"
# System test (../../rails-testing/SKILL.md):
#   visit projects_path  →  assert_text "No projects yet"; assert_link "New project"
#   fill_in "q", with: "zzz"; …  →  assert_text "No projects match"; assert_link "Clear search"
#   (error variant: stub the fetch to fail → assert the error empty state + a Retry control)
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
```
