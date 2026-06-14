# Rails Design

A suite of **Claude Code Agent Skills** for the **design layer** of a Ruby on
Rails app — the look, feel, usability, and accessibility of a full-stack
**Hotwire** web app on **Ruby 4.0.x** and **Rails 8.1.x**. The companion to
[**rails-skills**](https://github.com/jcuervo/rails-skills): that suite owns the
*mechanics* (models, controllers, Hotwire plumbing, tests, deploy); this one owns
the **visual/UX layer** on top — design tokens, components, layout, interaction
patterns, forms, accessibility, and visual QA.

The defining principle is the same: **maximally unopinionated, menu-driven**.
Every choice (view-component approach, UI kit, theming strategy, modal pattern,
pagination, …) is a **vetted menu** via `AskUserQuestion`, with the modern Rails
default marked **Recommended** — but the agent *asks* rather than dictating, unless
your project already constrains the pick. You choose the design stack; the skills
implement it correctly and verify it renders.

> These are **markdown skill files** (`SKILL.md` + `references/`), not a Rails app,
> a theme, or a gem. They teach Claude Code *how* to design Rails UIs; they run
> against *your* target project.

## What makes this suite different

- **Menu-first, ask-once.** Vetted options with one-line trade-offs; detect what's
  already installed (Tailwind v3/v4, daisyUI, ViewComponent/Phlex, Lookbook) and
  use it silently instead of re-asking.
- **Detect before generate.** Every skill reads your `Gemfile.lock`, `package.json`,
  CSS entrypoint, and `app/` layout to learn your existing design stack before acting.
- **Web-only, on purpose.** These skills shape the rendered HTML/CSS of a Hotwire
  web app. API-only apps have no UI — they stop at `rails-skills`.
- **Idempotent.** Patterns are safe on an existing app, not only a fresh `rails new`.
- **Verify by observing.** Output is markup and CSS, so verification *renders* it —
  boot the app and screenshot it, build the stylesheet, run `axe`, run a Capybara
  system test — to confirm the design actually works, not just that a file was written.
- **Composable, precisely invocable.** One skill per concern; they cross-link by
  relative path to each other and to `rails-skills`, and never duplicate coverage.

## The skills

Seven `design-*` skills across five layers. They assume the underlying mechanics
are owned by [`rails-skills`](https://github.com/jcuervo/rails-skills) and cross-link
into it (e.g. Turbo/Stimulus plumbing → `rails-hotwire`, the test stack →
`rails-testing`).

### Layer 0 — Foundations
| Skill | Use it to… |
|---|---|
| [`design-foundations`](design-foundations/SKILL.md) | **Start here.** Establish the design system primitives: color/spacing/type tokens (Tailwind v4 `@theme` or v3 config), theming, dark mode, and the modular scale. Detects your CSS stack first. |

### Layer 1 — Components
| Skill | Use it to… |
|---|---|
| [`design-components`](design-components/SKILL.md) | Choose a component architecture (ViewComponent / Phlex / ERB partials), adopt a UI kit (daisyUI / Flowbite / Tailwind UI / hand-rolled), and preview components in Lookbook. |

### Layer 2 — Structure & interaction
| Skill | Use it to… |
|---|---|
| [`design-layout-navigation`](design-layout-navigation/SKILL.md) | Build the app shell: navbars, sidebars, breadcrumbs, footers, responsive navigation, and pagination UX (Pagy). |
| [`design-interactions`](design-interactions/SKILL.md) | Hotwire-driven UX patterns: modals/dialogs, drawers, dropdowns, tabs, toasts/flash, inline editing, loading/skeleton states, empty states, infinite scroll. |
| [`design-forms`](design-forms/SKILL.md) | Form layout and validation UX: builders (`form_with` / simple_form / form objects), server-rendered error states via Turbo, multi-step flows, accessible inputs. |

### Layer 3 — Accessibility (canonical)
| Skill | Use it to… |
|---|---|
| [`design-accessibility`](design-accessibility/SKILL.md) | Meet **WCAG 2.2 AA**: ARIA patterns, focus management across Turbo frame/stream swaps, keyboard navigation, color contrast, screen-reader testing, and `axe` automation. The other skills cross-link here instead of repeating a11y guidance. |

### Layer 4 — Quality
| Skill | Use it to… |
|---|---|
| [`design-visual-qa`](design-visual-qa/SKILL.md) | Prove the UI: Capybara system tests for the rendered flows, visual-regression screenshots, automated `axe` checks, and Lookbook review. |

## How they fit together

```
                       design-foundations  (tokens · theming · dark mode)
                                │
                                ▼
                       design-components   (architecture · UI kit · Lookbook)
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                        ▼
 design-layout-navigation  design-interactions      design-forms
        │                       │                        │
        └───────────────────────┴───────────────────────┘
                                │   (all defer a11y to ↓)
                                ▼
                       design-accessibility   (WCAG 2.2 AA — canonical rubric)
                                │
                                ▼
                       design-visual-qa   (system tests · visual regression · axe)

   ── cross-links into rails-skills ──►  rails-hotwire · rails-controllers · rails-testing
```

`design-foundations` establishes the tokens every other skill consumes;
`design-accessibility` is the canonical a11y rubric the others link to rather than
duplicate. Where the *mechanics* live in `rails-skills`, these skills cross-link
there: `design-interactions` → `rails-hotwire` (Turbo/Stimulus), `design-forms` →
`rails-controllers`/`rails-models`, `design-visual-qa` → `rails-testing`.

## Installation

See **[INSTALL.md](INSTALL.md)** for the full options. Quickest path — copy the
skills into your Claude Code skills directory, alongside `rails-skills`:

```bash
git clone https://github.com/jcuervo/rails-design.git
cp -R rails-design/design-* ~/.claude/skills/        # personal scope
```

Install `rails-skills` next to it so the cross-links resolve. Then, in Claude Code
working on a Rails project, invoke a skill (e.g. `/design-foundations`) or just
describe the task — Claude routes to the right skill.

## License

[MIT](LICENSE) © 2026 Richard Gonzales.
