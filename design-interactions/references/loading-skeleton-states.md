# Loading & skeleton states

While Turbo fetches, give the user feedback that **doesn't shift layout**: skeleton
placeholders shaped like the final content, driven off the `aria-busy` state Turbo sets
during a request. The cheaper alternative is a single spinner. Skeletons win because they
reserve the final layout's space (no jump when content lands) and read as "this specific
thing is loading," not "something is happening." Turbo's request lifecycle/states are
owned by [../../rails-hotwire/SKILL.md](../../rails-hotwire/SKILL.md); the a11y of busy
states links to
[../../design-accessibility/references/focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md).

## Quick Pattern (skeleton + Turbo `aria-busy`)

A lazy frame shows a skeleton placeholder immediately and swaps in real content when it
loads. Turbo sets `aria-busy="true"` on the frame during the fetch — style off it.

```erb
<%# the frame loads its src lazily; the BODY here is the placeholder shown until it loads %>
<%= turbo_frame_tag "stats", src: dashboard_stats_path, loading: :lazy do %>
  <div class="grid grid-cols-3 gap-4" aria-hidden="true">
    <%# skeleton blocks mirror the final card layout → no shift when real content lands %>
    <% 3.times do %>
      <div class="h-24 rounded-lg bg-zinc-200 motion-safe:animate-pulse dark:bg-zinc-700"></div>
    <% end %>
  </div>
<% end %>
```

```css
/* Optional: drive a loading treatment purely off Turbo's busy state — no JS */
/* app/assets/tailwind/application.css (v4) or your stylesheet */
turbo-frame[aria-busy="true"] { opacity: .6; cursor: progress; }
turbo-frame[aria-busy="true"] [data-skeleton] { display: block; }
```

`loading: :lazy` defers the fetch until the frame is near the viewport; until the response
arrives, the placeholder above is what shows. Turbo flips `aria-busy` on the frame for the
duration of the request — assistive tech can perceive the busy state, and you can style it
without a controller. (Mark purely decorative skeleton markup `aria-hidden="true"` so it
isn't announced as content.)

## When to pick / not pick

- **Skeletons** — the default for content-shaped regions: cards, tables, lists, a profile
  header. They prevent layout shift and feel faster. Use when you know the final layout's
  shape and it occupies meaningful space.
- **Spinner** — for small, in-place actions where there's no layout to reserve (a button
  submitting, a tiny fragment). Simple, but jumpier and less informative; don't use a
  full-page spinner where a skeleton would hold the layout.
- **Nothing/optimistic** — for instant local actions, showing a spinner can feel *slower*.
  Reserve loading UI for waits the user will actually perceive (~>200ms).

## Deep Dive

- **Match the final layout exactly.** A skeleton that's a different size/shape than the
  real content **causes** the layout shift it's meant to prevent. Reuse the real
  component's dimensions/grid for the skeleton.
- **Drive styling off Turbo state, not a timer.** Turbo sets `aria-busy="true"` on
  `<turbo-frame>` (and `<html>` during Drive visits) for the request's duration and adds
  `data-turbo-*`/`.turbo-progress-bar` hooks; style `[aria-busy="true"]` so the busy
  treatment is always in sync with the actual request. (Turbo also drives the top progress
  bar for Drive navigations — keep it for full-page visits.)
- **Lazy frames are the cleanest skeleton vehicle.** `turbo_frame_tag id, src:, loading: :lazy`
  renders its block as the placeholder and fetches the real content on demand — no
  controller needed. The block content *is* the skeleton.
- **Reduced motion.** Gate the shimmer/pulse behind `motion-safe:` (or
  `prefers-reduced-motion`) so the animation doesn't run for users who opt out — the
  placeholder should still hold the space, just without motion.
- **Don't announce the skeleton as content.** Decorative placeholder blocks get
  `aria-hidden="true"`; the `aria-busy` state is what conveys "loading" to AT. For long
  loads, optionally push "Loading…"/"Loaded" into the shared live region
  ([focus-management-hotwire.md](../../design-accessibility/references/focus-management-hotwire.md)).
- **Don't trap focus on a skeleton.** It's transient and non-interactive — keep it out of
  the tab order.
- **Empty vs loading vs error are different.** A skeleton means "loading"; if the response
  is empty, render an empty state ([empty-states.md](empty-states.md)), not an endless
  skeleton.

## Common Pitfalls

- **Skeleton shape ≠ final shape** → content lands and the page jumps. Mirror the real
  layout's dimensions.
- **Loading state on a timer/JS instead of `aria-busy`** → drifts out of sync with the real
  request. Style off Turbo's busy attribute.
- **Animating the pulse with no `motion-safe:` guard** → ignores reduced-motion preference.
- **Skeleton announced as real content** → SR users hear gibberish. `aria-hidden="true"` on
  decorative placeholders; rely on `aria-busy` for the loading semantics.
- **Skeleton that never resolves on error** → looks hung. Swap to an error/empty state when
  the fetch fails.
- **Spinner for sub-100ms actions** → flashes and feels slower than doing nothing.

## Verify

```bash
bin/rails server -d && sleep 3
curl -fsS localhost:3000/dashboard -o /tmp/p.html
grep -qE 'loading="lazy"|loading: ?:lazy|loading=:lazy' /tmp/p.html && echo "✓ lazy frame present"
grep -qE 'animate-pulse|data-skeleton|class="[^"]*skeleton' /tmp/p.html && echo "✓ skeleton placeholder present"
grep -qE 'aria-busy' /tmp/p.html app/assets/tailwind/*.css 2>/dev/null && echo "✓ aria-busy styling hooked"
kill "$(cat tmp/pids/server.pid)"
# System test (Turbo needs a JS driver — ../../rails-testing/SKILL.md):
#   visit dashboard_path
#   assert_selector "turbo-frame#stats [aria-hidden='true']"   # skeleton shows first
#   assert_selector "turbo-frame#stats .stat-card"             # real content replaces it
#   # ideally assert no layout shift: capture positions before/after, or use a visual diff
#   # (visual regression is ../../design-visual-qa/SKILL.md)
bin/rails test test/system 2>/dev/null || bundle exec rspec spec/system
```
