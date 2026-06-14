# Contributing

Thanks for improving the Rails Design suite. This repo **authors Claude Code Agent
Skills** for the design layer of Ruby on Rails apps — the deliverable is markdown
(`SKILL.md` + `references/`), not running code. `project-brief.md` is the locked
source of truth for scope and conventions; `CLAUDE.md` is the operational guide.
Read both before contributing.

## Ground rules

- **Targets:** Ruby **4.0.x**, Rails **8.1.x**, Tailwind CSS **v4** (with a detect
  branch for v3). Lead menus with the modern Rails/Tailwind default marked
  **Recommended**, then offer alternatives.
- **Menu-driven, unopinionated.** Present choices via `AskUserQuestion`; mark exactly
  **one Recommended** per menu; ask unless the project already constrains the pick.
- **Detect before generate.** Read `Gemfile.lock`/`package.json`/the CSS entrypoint/
  `app/` first; use an installed pick silently.
- **Verify by rendering.** Every skill and every reference ends in **runnable**
  verification — and because the output is UI, "runnable" means *observable*: boot
  the app and screenshot, build the stylesheet, run `axe`, run a system test.
- **Cross-link, don't duplicate.** Reference siblings (and `rails-skills`) by
  relative path; never re-document a sibling's concern. The split is firm:
  **rails-design owns the visual/UX layer; rails-skills owns the mechanics.**
- **Accessibility is canonical, not copied.** Don't re-document ARIA/contrast/focus
  in each skill — link to `../design-accessibility/`.

## Adding a new menu option to an existing skill

1. Add a row to the skill's **Menu** table in `SKILL.md` — a concise one-line
   trade-off, not a sales pitch. Keep exactly one **Recommended**.
2. Add (or extend) the per-option deep dive in `references/`, following the house
   shape: **Quick Pattern** (install + minimum wiring) · **When to pick / not pick** ·
   **Deep Dive** · **Common Pitfalls** · **Verify** (runnable steps).
3. Update the **Problem → Reference** table if you added a file.
4. **Verify ecosystem facts.** Confirm version-specific names/flags/defaults (Tailwind
   v3 vs v4 config model, daisyUI major, Pagy API, gem names) via the official docs —
   or bake in a detect step rather than asserting a fact that drifts between releases.

## Adding a new skill

1. Mirror the house style of an existing `design-*` skill. `SKILL.md` carries:
   frontmatter (`name`, `description`, `metadata`; `user-invocable` +
   `argument-hint` where it helps) → Purpose → When to Apply / When NOT (cross-link
   siblings by relative path) → Detect Before You Generate → Menu → Decision Flow →
   Problem → Reference → Verify.
2. Keep `argument-hint` a **quoted string** (`"[x]"`), never a bare `[x]` (bare
   brackets parse as a YAML array and fail validation).
3. Honor the conventions in `CLAUDE.md` §"Conventions every skill must follow"
   (detect-before-generate, Web-only stance, idempotency, verify-by-rendering).

## Review before you submit

Every skill goes through the project's review loop (see `CLAUDE.md` →
"Authoring workflow"):

1. **Author** the `SKILL.md` + `references/`.
2. **Review** against the rubric in `.claude/agents/design-skill-reviewer.md` (run the
   `design-skill-reviewer` subagent on the skill directory).
3. **Close findings** — Blockers and Should-fixes are mandatory; apply Nits unless
   explicitly waived (note the waiver); resolve ecosystem-accuracy flags by verifying
   the claim or adding a `--help`/detect step.
4. State the close-out (e.g. "0 blockers, 2/2 should-fix, 3/3 nits") in your PR.

## House conventions checklist (quick self-review)

- [ ] Exactly one **Recommended** per menu.
- [ ] No dead cross-links; no orphan reference files; references one level deep use
      `../../design-X/...` (and `../../rails-X/...`) depth for clickable sibling links.
- [ ] No leaked absolute machine paths (`/Users/...`) in skill text.
- [ ] Every reference ends in a runnable **Verify** (render/screenshot/axe/system test).
- [ ] Accessibility guidance defers to `design-accessibility` rather than repeating it.
- [ ] Version-specific claims are verified or driven off a detect/`--help` step.

## Relationship to `rails-skills`

[`rails-skills`](https://github.com/jcuervo/rails-skills) is the sibling suite that
owns the Rails *mechanics*. This repo cross-links into it (e.g.
`../rails-hotwire/SKILL.md`) and must never re-document a concern it owns. When a
task is plumbing — routing, Turbo wiring, the test framework, deploy — route there,
don't reimplement it here.
