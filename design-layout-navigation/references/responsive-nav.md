# Responsive navigation

On a phone the navbar/sidebar can't show every link, so it collapses to a **hamburger**
that opens a **slide-in drawer/sheet**. This file owns the responsive *layout*: which
elements show at which breakpoint, and the drawer's structure. The open/close
mechanics — toggle, focus trap, Esc, scroll-lock — are owned by
[`../../design-interactions/references/drawers-dropdowns-tabs.md`](../../design-interactions/references/drawers-dropdowns-tabs.md);
don't re-implement them here.

## Quick Pattern

**Visibility split** — desktop links and the hamburger swap at the `md` breakpoint:

```erb
<%# inside _navbar.html.erb (navbar.md) %>
<ul class="hidden md:flex items-center gap-1"><%# … desktop links … %></ul>

<button class="md:hidden btn btn-ghost btn-sm" aria-label="Open menu"
        aria-controls="mobile-nav" aria-expanded="false"
        data-action="drawer#open">☰</button>
```

**The drawer/sheet** — the mobile layout the same links render into. Behavior comes from
design-interactions; here it's the responsive shell:

```erb
<%# app/views/layouts/_mobile_nav.html.erb — rendered once near </body> %>
<div id="mobile-nav" class="md:hidden">   <%# never shown on desktop %>
  <%# Native <dialog> is the recommended drawer base — design-interactions owns the JS %>
  <dialog data-drawer-target="dialog"
          class="m-0 ml-auto h-dvh w-72 max-w-[85vw] bg-base-100 p-0
                 backdrop:bg-black/40">
    <nav aria-label="Mobile" class="flex h-full flex-col gap-1 overflow-y-auto p-4">
      <button class="self-end btn btn-ghost btn-sm" aria-label="Close menu"
              data-action="drawer#close">✕</button>
      <%= nav_link "Dashboard", dashboard_path %>   <%# same nav_link as desktop %>
      <%= nav_link "Projects",  projects_path %>
      <%= nav_link "Team",      team_path %>
    </nav>
  </dialog>
</div>
```

One source of links, rendered in both places — extract a `_nav_links.html.erb` partial so
desktop and drawer never drift.

## When to pick / not pick

- **Hamburger → drawer** — the default mobile pattern for a navbar or a sidebar with more
  than ~3 links. Slides in from the side, dims the page, lists the full nav.
- **No collapse (always-visible bar)** — only when there are 2–3 short links that fit a
  narrow screen. Don't hide trivially small navs behind a tap.
- **Bottom tab bar** — an alternative for app-like mobile UIs with ≤5 top destinations;
  more native-feeling than a drawer but costs vertical space. Pick one, not both.

## Deep Dive

- **Breakpoints are mobile-first.** Base styles target the phone; `md:` (≥768px by
  default) and up add the desktop layout. So `hidden md:flex` = hidden on mobile, flex on
  desktop; `md:hidden` = shown on mobile, hidden on desktop. Confirm your breakpoint —
  Tailwind v4 defines them in `@theme` (`--breakpoint-md`), v3 in `theme.screens`; detect
  the major rather than assuming.
- **Two renders, one list.** The hamburger and the drawer hold the *same* destinations as
  the desktop bar. Render a shared `_nav_links` partial in both so adding a link updates
  both automatically. Reuse the [`nav_link`](breadcrumbs-active-states.md) helper so active
  state works in the drawer too.
- **`<dialog>` as the drawer base.** A native `<dialog>` gives a focus trap, `Esc` to
  close, and `::backdrop` for free — which is exactly why design-interactions recommends
  it. Here you only style it as a side sheet (`ml-auto h-dvh w-72`, slide via
  `translate-x`); the `showModal()`/`close()` calls and focus return live there.
- **Width and reach.** A drawer that's `w-72 max-w-[85vw]` leaves a tap-to-dismiss gutter
  and never exceeds the screen. `h-dvh` (not `h-screen`) accounts for mobile browser UI.
- **The hamburger's attributes belong here.** `aria-label`, `aria-controls="mobile-nav"`,
  and `aria-expanded` (toggled by the controller) make the icon button announce itself and
  its state — the markup is layout; design-accessibility owns the *why*
  ([`../../design-accessibility/references/keyboard-navigation.md`](../../design-accessibility/references/keyboard-navigation.md)).
- **Sidebars collapse the same way.** A desktop sidebar is `hidden md:block`; on mobile the
  identical nav renders inside the drawer. See [sidebar.md](sidebar.md).
- **Don't `display:none` then animate.** Toggling `hidden` kills CSS transitions. Animate
  `translate-x`/opacity and let `<dialog>`/`inert` handle visibility — again, the province
  of design-interactions.

## Common Pitfalls

- **Duplicated link lists** that drift → desktop has a link the drawer is missing. Render
  one shared partial in both.
- **Wrong breakpoint direction** (`md:hidden` where you meant `hidden md:flex`) → links
  vanish on desktop or the hamburger shows everywhere. Remember: base = mobile.
- **Drawer with no max-width** (`w-screen`) → covers the whole viewport with no way to tap
  out. Cap it (`max-w-[85vw]`) and keep a dimmed backdrop.
- **Unlabeled hamburger / no `aria-expanded`** → an icon button SR users can't identify or
  read state from. Add both.
- **Re-documenting the toggle here** → drift with design-interactions. Link out; keep this
  file about *which element shows when*.
- **`h-screen` drawer** → clipped or scrolled under mobile browser chrome. Use `h-dvh`.

## Verify

```bash
bin/rails server -d && sleep 3
curl -fsS localhost:3000/ -o /tmp/resp.html -w "root=%{http_code}\n"
grep -qE 'md:hidden'              /tmp/resp.html && echo "✓ hamburger hidden on desktop"
grep -qE 'hidden md:flex|md:block' /tmp/resp.html && echo "✓ desktop nav hidden on mobile"
grep -qiE 'aria-label="Open menu"' /tmp/resp.html && echo "✓ hamburger labeled"
kill "$(cat tmp/pids/server.pid)"
# Render at 375px wide: the desktop links hide, the hamburger shows, and tapping it opens
# the drawer with the SAME links + active state. At ≥768px the bar is back and the
# hamburger is gone. Open/close/focus-trap behavior + its tests: ../../design-interactions/.
```
