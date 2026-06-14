# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This repo **authors a suite of Claude Code Agent Skills for designing Ruby on Rails
UIs** — it is *not* itself a Rails application. The deliverable is markdown skill
files (`SKILL.md` + `references/`), not running code. There is no Gemfile, build
step, linter, or test harness at the repo level.

It is the **design-layer companion** to [`rails-skills`](https://github.com/jcuervo/rails-skills),
which owns the Rails *mechanics*. This suite owns the **visual/UX layer** on top and
cross-links into `rails-skills` rather than duplicating it.

**`project-brief.md` is the source of truth.** Read it before doing anything. It
holds the locked scope, the skill list, the house style, and the rationale behind
every decision. Do not re-litigate decisions recorded there.

## Locked decisions (do not re-ask)

- **Targets:** Ruby **4.0.x**, Rails **8.1.x**, Tailwind CSS **v4** (detect-branch to v3).
- **Scope:** the **design layer of full-stack Hotwire web apps** — tokens, components,
  layout, interactions, forms, accessibility, visual QA. **Web-only:** API-only apps
  have no UI; these skills don't apply to them (they stop at `rails-skills`).
- **Style:** **Menu-driven and maximally unopinionated** — every concern is asked via
  `AskUserQuestion`, including the modern defaults. The current default (Rails 8 /
  Tailwind v4 / daisyUI) is marked **Recommended** within each menu, but the agent
  still asks unless a pick is already installed in the target project.
- **7 authored skills** (`design-*`), each one directory with `SKILL.md` + `references/`.
- **`design-accessibility` is the canonical a11y rubric.** Other skills cross-link to
  it for ARIA/contrast/focus/keyboard guidance rather than re-documenting it — the same
  way `rails-skills`' quality skills reuse `rails-audit`'s checklists.
- **Cross-links into `rails-skills` are by relative sibling path** (`../rails-hotwire/`,
  `../rails-testing/`, `../rails-controllers/`, `../rails-models/`), assuming both
  suites are installed side-by-side under `~/.claude/skills/`. Links degrade gracefully.
- **Distribution:** public GitHub repo, MIT license. Needs README, INSTALL, LICENSE, CONTRIBUTING.

## The 7 skills (and what each owns)

- `design-foundations` — design tokens (Tailwind v4 `@theme` / v3 config), theming,
  dark mode, typography & spacing scale, color/contrast foundations. **Entry skill;
  others consume its tokens.**
- `design-components` — component architecture (ViewComponent / Phlex / ERB partials),
  UI kit (daisyUI / Flowbite / Tailwind UI / hand-rolled), Lookbook previews.
- `design-layout-navigation` — app shell, navbar, sidebar, breadcrumbs, footer,
  responsive nav, pagination UX (Pagy).
- `design-interactions` — Hotwire-driven UX patterns: modals, drawers, dropdowns,
  tabs, toasts/flash, inline editing, loading/skeleton states, empty states, infinite
  scroll. **Owns the visual shape; `../rails-hotwire/` owns the Turbo/Stimulus plumbing.**
- `design-forms` — form layout, validation/error UX (server-rendered via Turbo),
  multi-step forms, accessible inputs. **Defers params to `../rails-controllers/`,
  validations to `../rails-models/`.**
- `design-accessibility` — WCAG 2.2 AA, ARIA, focus management for Turbo swaps,
  keyboard nav, color contrast, screen-reader testing, `axe`. **Canonical; cross-linked
  by the others.**
- `design-visual-qa` — UI system tests, visual regression, `axe` automation, Lookbook
  review. **Owns the visual assertions; `../rails-testing/` owns the test stack.**

## House style for authoring a skill

Mirror the existing `design-*` skills and the `rails-*` reference implementation
(`../rails-skills/rails-hotwire/`, `../rails-skills/rails-testing/`). Each `SKILL.md`:

1. **Frontmatter** — `name`, `description`, `metadata` (`owner: rails-design`,
   `status`); add `user-invocable` + `argument-hint` (quoted string).
2. **Purpose** — one paragraph.
3. **When to Apply / When NOT to Apply** — cross-link siblings (and `rails-skills`) by
   relative path; never duplicate a sibling's coverage.
4. **Detect Before You Generate** — bash that reads `Gemfile.lock`/`package.json`/the
   CSS entrypoint/`app/` to learn the existing design stack.
5. **Menu** — table of vetted options, one-line trade-off each, exactly one **Recommended**.
6. **Decision Flow** — selection criteria, not opinions.
7. **Problem → Reference table** mapping tasks to `references/` files.
8. **Verify** — runnable, *observable* verification (render + screenshot, build CSS,
   `axe`, system test).

Per-option deep dives in `references/`: **Quick Pattern** (install + minimum wiring) ·
**When to pick / not pick** · **Deep Dive** · **Common Pitfalls** · **Verify** (runnable).

## Conventions every skill must follow

- **Detect before generate.** Read `Gemfile.lock`/`package.json`/CSS entrypoint/`app/`
  to learn the target app's Tailwind major (v3 config vs v4 `@theme`), component
  framework, and UI kit before acting; if a menu's pick is already installed, use it
  silently instead of asking.
- **Web-only awareness.** These skills assume a rendered UI. If `config.api_only` is
  true, there is no design layer — stop and route to `rails-skills`.
- **Idempotent.** Patterns must be safe to apply to an existing app, not only a fresh
  `rails new`.
- **Verify by rendering.** Every skill ends with runnable verification that *observes*
  the UI (boot + screenshot, `tailwindcss:build`/`assets:precompile`, `axe`, Capybara
  system test) — not just "a file was written."
- **Accessibility defers to the canonical skill.** Link to `../design-accessibility/`
  instead of repeating ARIA/contrast/focus rules.

## Authoring workflow (the build loop — follow for every skill)

1. **Author** `SKILL.md` + `references/` per the house style above.
2. **Verify ecosystem facts while authoring** — confirm version-specific names/flags/
   defaults (Tailwind v3 vs v4 config, daisyUI major, Pagy API, gem names, generator
   behavior) via official docs and web search. Prefer baking in a detect step over
   asserting a fact that drifts between releases.
3. **Review** — run the `design-skill-reviewer` subagent on the skill directory
   (`.claude/agents/design-skill-reviewer.md`). It checks rubric conformance, not
   Rails/CSS runtime correctness.
   - *Session caveat:* if the subagent isn't yet an available `subagent_type` this
     session, run the same rubric via a `general-purpose` agent told to read
     `.claude/agents/design-skill-reviewer.md` as its instructions.
4. **Close findings** — Blockers and Should-fixes are mandatory; apply Nits unless
   explicitly waived; resolve accuracy flags by verifying or adding a detect step.
   Then state the close-out (e.g. "0 blockers, 2/2 should-fix, 3/3 nits").
5. **Re-review if blockers existed.** Nit-only passes don't require a re-run.
6. **Record + advance** — move to the next skill in the brief's build order.

## Build order

`design-foundations` → `design-accessibility` (canonical, built early so others can
link it) → `design-components` → `design-layout-navigation` → `design-interactions` →
`design-forms` → `design-visual-qa` (last; depends on all).

## Note on "tests" and "running" in this repo

There is nothing to build or run *here*. The runnable verification lives **inside**
the skills (commands the agent runs against a target Rails app), not as a repo test
suite. To sanity-check an authored skill, install it (copy into `~/.claude/skills/`)
and invoke it against a scratch full-stack Rails app.
