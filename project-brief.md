# Project Brief — Rails Design

The locked source of truth for the `rails-design` skill suite. Settled with the user
across a planning discussion; do not re-litigate.

## Goal

Build composable Claude Code Agent Skills for the **design layer** of Ruby on Rails
apps — UI and UX for full-stack Hotwire web applications. The design-layer companion
to [`rails-skills`](https://github.com/jcuervo/rails-skills) (which owns the
mechanics). Maximally unopinionated, menu-driven, detect-first, verify-by-rendering —
the same house style as `rails-skills`.

## Decisions locked in

- **Home/naming:** standalone `rails-design` repo, skills named `design-*`.
- **Opinionation:** menu-driven, unopinionated — match `rails-skills` exactly (one
  Recommended per menu, ask unless the project constrains the pick).
- **Scope:** 7 focused skills (below). Web-only — API-only apps have no design layer.
- **Targets:** Ruby 4.0.x, Rails 8.1.x, Tailwind CSS v4 (detect-branch to v3).
- **Accessibility is canonical:** `design-accessibility` is the shared a11y rubric the
  other skills link to instead of duplicating.
- **Cross-suite split:** rails-design owns the visual/UX layer; `rails-skills` owns the
  mechanics. Cross-link into it (`../rails-hotwire/`, `../rails-testing/`,
  `../rails-controllers/`, `../rails-models/`); never re-document its concerns.

## Skill suite (5 layers, 7 skills)

**Layer 0 — Foundations**
- `design-foundations` — entry skill. Detects the CSS/JS/view stack, then establishes
  design tokens (Tailwind v4 `@theme` or v3 `tailwind.config.js`), theming, dark mode,
  typography & spacing scale, and color/contrast foundations.
  References: `tokens-tailwind-config.md`, `theming-daisyui.md`, `css-variables.md`,
  `dark-mode.md`, `typography-scale.md`, `color-and-contrast.md`.

**Layer 1 — Components**
- `design-components` — component architecture + UI kit + previews.
  Menus: architecture (ViewComponent *Rec* | Phlex | ERB partials); UI kit (daisyUI
  *Rec* | Flowbite | Tailwind UI | hand-rolled); previews (Lookbook *Rec* | none).
  References: `viewcomponent.md`, `phlex.md`, `erb-partials.md`, `ui-kit-daisyui.md`,
  `ui-kit-flowbite.md`, `lookbook-previews.md`, `component-anatomy.md`.

**Layer 2 — Structure & interaction**
- `design-layout-navigation` — app shell, navbar, sidebar, breadcrumbs, footer,
  responsive nav, pagination UX.
  References: `app-shell.md`, `navbar.md`, `sidebar.md`, `breadcrumbs-active-states.md`,
  `responsive-nav.md`, `pagination-pagy.md`.
- `design-interactions` — Hotwire-driven UX patterns. Owns the visual shape;
  `../rails-hotwire/` owns the plumbing.
  References: `modals-dialogs.md`, `drawers-dropdowns-tabs.md`, `toasts-flash.md`,
  `inline-editing.md`, `loading-skeleton-states.md`, `empty-states.md`,
  `infinite-scroll.md`.
- `design-forms` — form layout & validation UX. Defers params/validations to
  `../rails-controllers/` / `../rails-models/`.
  References: `form-builder.md`, `validation-error-ux.md`, `multi-step-forms.md`,
  `input-patterns.md`, `form-accessibility.md`.

**Layer 3 — Accessibility (canonical)**
- `design-accessibility` — WCAG 2.2 AA, ARIA, focus management for Turbo swaps,
  keyboard nav, color contrast, screen-reader testing, `axe`.
  References: `wcag-checklist.md`, `aria-patterns.md`, `focus-management-hotwire.md`,
  `keyboard-navigation.md`, `color-contrast.md`, `screen-reader-testing.md`,
  `axe-system-tests.md`.

**Layer 4 — Quality**
- `design-visual-qa` — UI system tests, visual regression, `axe` automation, Lookbook
  review. Owns the visual assertions; `../rails-testing/` owns the test stack.
  References: `system-tests-ui.md`, `visual-regression.md`, `accessibility-tests.md`,
  `lookbook-review.md`.

## Skill anatomy (house style)

`SKILL.md` per skill: frontmatter (`name`, `description`, `metadata: {owner:
rails-design, status}`, `user-invocable`, `argument-hint` quoted) → Purpose → When to
Apply / When NOT → Detect Before You Generate → Menu (one Recommended each) → Decision
Flow → Problem → Reference → Verify.

`references/<topic>.md`: Quick Pattern · When to pick / not pick · Deep Dive · Common
Pitfalls · Verify (runnable, observable).

## Cross-cutting conventions

- **Menu-first**, exactly one Recommended, ask unless detected.
- **Detect before generate** — Tailwind major (v3 config vs v4 `@theme`), component
  framework, UI kit, Lookbook, from `Gemfile.lock`/`package.json`/CSS entrypoint/`app/`.
- **Web-only** — stop on `config.api_only`.
- **Idempotent** — safe on an existing app.
- **Verify by rendering** — boot + screenshot, build CSS, `axe`, system test.
- **Cross-link, don't duplicate** — siblings + `rails-skills` by relative path;
  accessibility defers to `design-accessibility`.

## Build order

scaffolding → `design-foundations` → `design-accessibility` → `design-components` →
`design-layout-navigation` → `design-interactions` → `design-forms` →
`design-visual-qa`.

## Ecosystem facts to keep verified (drift-prone)

- **Tailwind v4** moved configuration from `tailwind.config.js` to CSS-first `@theme`;
  `tailwindcss-rails` v4 ships Tailwind v4. Detect the major before asserting a config
  model.
- **daisyUI 5** is current (Tailwind v4 plugin via CSS `@plugin`); daisyUI 6 expected 2026.
- **Pagy** API is very drift-prone (9.x → 43.0 renumbering, keyset/cursor additions);
  keep it detect-driven and link to current docs, don't hardcode the API.
- **Rails 8** defaults: Propshaft asset pipeline, importmap-rails for JS, `--css=tailwind`
  preconfigures `tailwindcss-rails`. Confirm via `rails new --help` rather than asserting.
